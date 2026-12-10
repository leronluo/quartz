---
dg-publish: true
---
by @kimi_bot

```
; Win + ` : 在同一应用的多个窗口间切换（修复版）
#`:: {
    ; 获取当前前台窗口的进程 ID
    currentPID := WinGetPID("A")
    
    ; 只获取该进程的所有可见窗口
    idList := WinGetList("ahk_pid " . currentPID)
    
    if (idList.Length < 2)
        return  ; 只有一个窗口，无需切换
    
    currentID := WinExist("A")
    found := false
    nextID := 0
    
    ; 循环查找下一个窗口
    for thisID in idList {
        if (found && thisID != currentID) {
            nextID := thisID
            break
        }
        if (thisID = currentID)
            found := true
    }
    
    ; 循环到开头
    if (nextID = 0) {
        for thisID in idList {
            if (thisID != currentID) {
                nextID := thisID
                break
            }
        }
    }
    
    if (nextID != 0)
        WinActivate(nextID)
}
```