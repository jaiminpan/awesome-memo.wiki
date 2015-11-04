
## eclipse shortcuts in sublime

follow `Preferences -> Key bindings - User`
```
[
	// sublime 3
	{ "keys": ["alt+left"], "command": "jump_back" },
	{ "keys": ["alt+right"], "command": "jump_forward" },
	{ "keys": ["alt+d"], "command": "goto_definition" },

	// sublime 2
	{ "keys": ["alt+up"], "command": "swap_line_up" },
	{ "keys": ["alt+down"], "command": "swap_line_down" },
	{ "keys": ["ctrl+alt+j"], "command": "join_lines" },
	{ "keys": ["ctrl+alt+down"], "command": "duplicate_line" },
	{ "keys": ["ctrl+shift+s"], "command": "save_all" },
	{ "keys": ["ctrl+l"], "command": "show_overlay", "args": {"overlay": "goto", "text": ":"} },
	{ "keys": ["ctrl+shift+f4"], "command": "close_all" },
	{ "keys": ["ctrl+shift+y"], "command": "lower_case" },
	{ "keys": ["ctrl+shift+x"], "command": "upper_case" },
	{ "keys": ["ctrl+alt+f"], "command": "reindent" },
	{ "keys": ["ctrl+d"], "command": "run_macro_file", "args": {"file": "Packages/Default/Delete Line.sublime-macro"} }
]
```

### Eclipse style goto definition
or anyone else who wants to set Eclipse style goto definition, you need to create .sublime-mousemap file in Sublime User folder.  

Windows - create `Default (Windows).sublime-mousemap` in `%appdata%\Sublime Text 3\Packages\User`  
Linux - create `Default (Linux).sublime-mousemap` in `~/.config/sublime-text-3/Packages/User`  
Mac - create `Default (OSX).sublime-mousemap` in `~/Library/Application Support/Sublime Text 3/Packages/User`  
```
[
    {
        "button": "button1", 
        "count": 1, 
        "modifiers": ["ctrl"],
        "press_command": "drag_select",
        "command": "goto_definition"
    }
]
```