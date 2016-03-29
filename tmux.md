
## Mac 安装配置使用 Tmux


### 安装:

```
brew install tmux    # 安装tmux

```

### 常用操作:

```
tmux attach                    # 可以当启动tmux使用- -.
tmux new-session -s rails      # 创建rails 会话
tmux new-session -s rails -d   # 在后台创建rails
tmux list-sessions / tmux ls   # 列出所有正在运行的会话
tmux a -t rails                # 进入rails 会话
tmux kill-session -t rails     # 关闭rails 会话
tmux kill-server               # 关闭tmux服务，所有的会话将被关闭

```

### 常用快捷键:

- 进入 tmux 下, 默认的 Ctrl + B, 进入命令模式.
- 如下操作, 都是在命令模式下,进行.


```
Ctrl B   d         #隐藏会话
Ctrl B   c         #新开一个窗口
Ctrl B   &         #退出当前窗口
Ctrl B   ,         #重命名窗口

Ctrl B   n         #切换到下个窗口
Ctrl B   p         #切换到上个窗口
Ctrl B   l         #切换到最后一个窗口
Ctrl B   数字       #切换到第几个窗口
Ctrl B    w        #以菜单的方式显示和选择窗口

Ctrl B  ”           #横向分割窗口
Ctrl B  %           #纵向分割窗口
Ctrl B   o          #跳到下一个分割窗口

Ctrl B   上下左右    #跳到指定方向的分割窗口
Ctrl B   x         #关闭当前分割窗口
Ctrl B   !         #关闭所有分割窗口
C Ctrl-方向键       #调整分割窗口大小

Ctrl B   ?        # 显示快捷键帮助
Ctrl B   t        # 显示时钟

Ctrl B   [          # 进入拷贝模式，可以使用上下左右键或者触摸板来翻页，Ctrl + C 退出
Ctrl B   ]          # 粘贴
Ctrl B   space      # （拷贝模式）开始复制

```
