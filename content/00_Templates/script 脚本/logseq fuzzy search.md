---
dg-publish: true
---


des: 适合logseq fuzzy search搜索 用fzf grep搜索文件内容 batcat预览 并用execute 用code打开文件



```
nano ~/.bashrc
```

```
# Logseq 全文搜索快捷指令
fzg() {
  rg --line-number --column --no-heading --color=always --smart-case "." | \
    fzf --ansi \
        --delimiter : \
        --preview 'batcat --color=always --style=numbers --highlight-line {2} {1}' \
        --preview-window 'right:60%:wrap' \
        --bind "enter:execute(code --goto {1}:{2})"
}
```

```
source ~/.bashrc
```

wsl 命令行操作

```
 cd /mnt/d
 cd 02_Var_files/'logseq vaults'
```



# source
---
[[LOG Logseq 命令行搜索]]

