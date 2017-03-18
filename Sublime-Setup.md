## This wiki tells me how i need to setup my Sublime Text Editor

### Install sublime (duplicate from [here](http://askubuntu.com/questions/172698/how-do-i-install-sublime-text-2-3))

For Sublime-Text-2:
* sudo add-apt-repository ppa:webupd8team/sublime-text-2
* sudo apt-get update
* sudo apt-get install sublime-text

For Sublime-Text-3:
* sudo add-apt-repository ppa:webupd8team/sublime-text-3
* sudo apt-get update
* sudo apt-get install sublime-text-installer

### Install wbond

* open [this](https://packagecontrol.io/installation)
* do ctrl+tilde
* paste the `import urllib.request,os,hashlib; h = ....` to the space provided in sublime
* wait until the package manager instalation complete

### to install or use package function use `ctrl+shift+p`
### other package to use and install

* vintage
* git
* less

### More config (Key Binding - User)
```
[
    { "keys": ["ctrl+shift+r"], "command": "reveal_in_side_bar"},
    { "keys": ["ctrl+shift+f5"], "command": "refresh_folder_list" },
    { "keys": ["alt+shift+f"], "command": "reindent", "args": {"single_line": false}}
]
```

### More config (Settings - User)
```
{
    "file_exclude_patterns":
    [
        "*.pyc",
        "*.pyo",
        "*.exe",
        "*.dll",
        "*.obj",
        "*.o",
        "*.a",
        "*.lib",
        "*.so",
        "*.dylib",
        "*.ncb",
        "*.sdf",
        "*.suo",
        "*.pdb",
        "*.idb",
        ".DS_Store",
        "*.class",
        "*.psd",
        "*.db",
        "*.sublime-workspace",
        "tags"
    ],
    "folder_exclude_patterns":
    [
        ".svn",
        ".git",
        ".hg",
        "CVS",
        "vendor",
    ],
    "ignored_packages":
    [
        "Vintage"
    ],
    "tab_size": 4,
    "translate_tabs_to_spaces": true,
    "trim_trailing_white_space_on_save": true
}
```

more can be found in
`http://docs.sublimetext.info/en/latest/extensibility/packages.html`