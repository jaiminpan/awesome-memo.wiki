# PostgreSQL全文检索
从PostgreSQL 8.3自带支持全文检索功能，在之前的版本中需要安装配置tsearch2才能使用。
* [[PostgreSQL全文检索1|PostgreSQL全文检索1]]
* [[PostgreSQL全文检索2|PostgreSQL全文检索2]]

## 4. 自动更新处理的触发器(Triggers for Automatic Updates)
在我们作全文检索的时候，当我们使用单独的列来存储索引文件的时候，我们一定需要创建一个触发器，当涉及索引字段的其他列的内容改变的时候，索引文件也要相应的改变，postgre提供两个触发器可以实现该功能，也可以自定义触发器。

这两个触发器的为：

	    tsvector_update_trigger(tsvector_column_name, config_name, text_column_name [, ... ])
	    tsvector_update_trigger_column(tsvector_column_name, config_column_name, text_column_name [, ... ])

这个函数可以自动把一个或者多个文本字段，计算生成索引字段。例如：我们创建一个表

	CREATE TABLE messages (
	    title       text,
	    body        text,
	    tsv         tsvector//索引字段
	);

	CREATE TRIGGER tsvectorupdate BEFORE INSERT OR UPDATE
	ON messages FOR EACH ROW EXECUTE PROCEDURE
	tsvector_update_trigger(tsv, 'pg_catalog.english', title, body);
创建触发器，字段title和body都是文本字段，他们索引后的字段为tsv,这里使用postgre自带的分词规则pg_catalog.english。
向表中插入一条数据。

	INSERT INTO messages VALUES('title here', 'the body text is here');

	SELECT * FROM messages;
	   title    |         body          |            tsv             
	------------+-----------------------+----------------------------
	 title here | the body text is here | 'bodi':4 'text':5 'titl':1
可以看到tsv字段自动加入的数据，并且经过tsvector处理。  
接下来我们测试一下检索

	SELECT title, body FROM messages WHERE tsv @@ to_tsquery('title & body');
上面这个查询，查不到结果。

	SELECT title, body FROM messages WHERE tsv @@ to_tsquery('english','title & body');
	   title    |         body          
	------------+-----------------------
	 title here | the body text is here
注意: 看上面的查询条件，在进行全文检索的时候，在创建索引时，使用的分词方式，与检索时使用的分词方式一定要想同，否则查询的结果就会有问题。

创建触发器后，不论title或者body那个字段改变，都会自动反射给tsv,索引会自动更新。

上面这中自带的触发器很有局限性，比如说，在建立索引的时候title和body要有不同的权重，上面的触发器就能达到我们想要的效果，下面是一个 pl/pgsql 触发器。

	CREATE FUNCTION messages_trigger() RETURNS trigger AS $$
	begin
	  new.tsv :=
	     setweight(to_tsvector('pg_catalog.english', coalesce(new.title,'')), 'A') ||
	     setweight(to_tsvector('pg_catalog.english', coalesce(new.body,'')), 'D');
	  return new;
	end
	$$ LANGUAGE plpgsql;

	CREATE TRIGGER tsvectorupdate BEFORE INSERT OR UPDATE
	ON messages FOR EACH ROW EXECUTE PROCEDURE messages_trigger();

## 5. 索引统计函数

	ts_stat(sqlquery text, [ weights text, ] OUT word text, OUT ndoc integer, OUT nentry integer)
返回的是统计的纪录
* word text — 索引中的词条
* ndoc integer — 词条在索引中出现的次数
* nentry integer — 词条在文档中出现的总次数

例如：

	SELECT * FROM ts_stat('SELECT tsv FROM messages')
	ORDER BY nentry DESC, ndoc DESC, word
	LIMIT 10;

查询的结果为

	  word     ndoc  nentry
	------------------------
	  test     2      3
	  title    2      2
	  test     1      2
	  body     1      1
上面可以看到，通过ts_stat函数就可以看到索引列中的分词的情况。

## 6. 词典(Dictionaries)

词典就是被用来过滤掉一些不被关注的词（在检索的时候），并且对词句规格化，是为了相同的词在不同的来源的文档中可以被匹配。一个成功分词（格式化的）的词称为词条。除了能提高检索的质量外，分词的规格化，过滤词，还能够减少文档索引的大小，这样可以提高性能。标准化的词也不能总是符合语言学意义，并且总是依赖于应用所在的环境。

简单举例：
例如一些颜色名称，将会被替换成其相对应的16进制的值，如 red,green,blue ->FF0000, 00FF00, 0000FF 等。
如果要制定小数，我们可以去掉一些小数的位数，来减少范围。如 3.14159265359 ,3.1415926,这两个小数如果是保留小数点后两位小数，那么格式化后他们的值将都是 3.14。

postgresql提供了一些预定义的词典面向多种语言的，并且还有几个预定义的模版，可以根据用户的需要自定义词典。

#### 屏蔽词(Stop Words)
stop words 是一个很普遍并且在每个文档中几乎都能出现的的词，并且这个词没有实际的意义，因此在全文检索的文档中他么将被忽略。例如 英文文本内容中单词 像 a 和like，他们不需要存储在索引中，但是他会影响词所在文档的位置。

	SELECT to_tsvector('english','in the list of stop words');
	        to_tsvector
	----------------------------
	 'list':3 'stop':5 'word':6

并且相关度的计算与是否存在stop words是十分不同的,如: 

	SELECT ts_rank_cd (to_tsvector('english','in the list of stop words'), to_tsquery('list & stop'));
	 ts_rank_cd
	------------
	       0.05

	SELECT ts_rank_cd (to_tsvector('english','list stop words'), to_tsquery('list & stop'));
	 ts_rank_cd
	------------
	        0.1

#### 简单词典

使用简单词典,自定义词典,如:

	CREATE TEXT SEARCH DICTIONARY public.simple_dict (
	    TEMPLATE = pg_catalog.simple,
	    STOPWORDS = english
	);

上面例子中的 english是表示的stop words的名字,这个stop words的全名因该是$sharedir/tsearch_data/english.stop,$sharedir也就是postgresql的安装目录下.现在我们使用一下新建的词典.如:

	SELECT ts_lexize('public.simple_dict','YeS');
	 ts_lexize
	-----------
	 {yes}

	SELECT ts_lexize('public.simple_dict','The');
	 ts_lexize
	-----------
	 {}
还有几个postgresql中自带的词典，  
 Simple Dictionary, Synonym Dictionary, Thesaurus Dictionary, Ispell Dictionary, Snowball Dictionary  
这里不再详细介绍了。

## 7. 全文检索的测试和调试

#### ts_debug函数用来调试全文检索的
这个函数显示的是文档的每个词条通过基本词典的分析和处理的信息。这个函数返回的信息为：  

	alias text — short name of the token type
	文本别名-词的类型名称

	description text — description of the token type
	描述-描述词的类型

	token text — text of the token
	词内容-词的文本内容

	dictionaries regdictionary[] — the dictionaries selected by the configuration for this token type
	词典-词的配置所选择的词典

	dictionary regdictionary — the dictionary that recognized the token, or NULL if none did
	词典

	lexemes text[] — the lexeme(s) produced by the dictionary that recognized the token, or NULL if none did; an empty array ({}) means it was recognized as a stop word
	处理后的词条

Here is a simple example:

	SELECT * FROM ts_debug('english','a fat  cat sat on a mat - it ate a fat rats');
	   alias   |   description   | token |  dictionaries  |  dictionary  | lexemes 
	-----------+-----------------+-------+----------------+--------------+---------
	 asciiword | Word, all ASCII | a     | {english_stem} | english_stem | {}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | fat   | {english_stem} | english_stem | {fat}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | cat   | {english_stem} | english_stem | {cat}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | sat   | {english_stem} | english_stem | {sat}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | on    | {english_stem} | english_stem | {}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | a     | {english_stem} | english_stem | {}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | mat   | {english_stem} | english_stem | {mat}
	 blank     | Space symbols   |       | {}             |              | 
	 blank     | Space symbols   | -     | {}             |              | 
	 asciiword | Word, all ASCII | it    | {english_stem} | english_stem | {}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | ate   | {english_stem} | english_stem | {ate}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | a     | {english_stem} | english_stem | {}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | fat   | {english_stem} | english_stem | {fat}
	 blank     | Space symbols   |       | {}             |              | 
	 asciiword | Word, all ASCII | rats  | {english_stem} | english_stem | {rat}


#### 分析器测试(ts_parse)
ts_parse函数分析文档并且返回一串记录，每一个解析后的词都有一个tokid，和的分词。如

	SELECT * FROM ts_parse('default', '123 - a number');
	 tokid | token
	-------+--------
	    22 | 123
	    12 |
	    12 | -
	     1 | a
	    12 |
	     1 | number


## 7. gist 和 gin的索引类型(GiST and GIN Index Types)

这两种索引都能用在提高全文检索的速度，注意全文检索不一定非要使用索引，但是万一当一个字段被固定规律搜索时，使用索引将会有很好的效果。

	CREATE INDEX name ON table USING gist(column);
创建索引 gist 索引字段的类型可以是 tsvector 或者 tsquery.
 
	CREATE INDEX name ON table USING gin(column);
创建索引 gin 索引字段的类型必须是 tsvector;