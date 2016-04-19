
# Mac 包管理工具 homebrew :


## 安装 homebrew:

- [官网:](http://brew.sh/)


### 安装脚本命令:

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

```



## brew instal:

### 常用命令:

- brew list
- brew info xxx
- brew install xxx

### 必装软件:

```
brew install cask

brew install git
brew install subversion
brew install mercurial

brew install wget
brew install curl

brew install zsh     # shell
brew install fish    # shell
brew install grc     # 高亮插件
brew install tmux
brew install openssl

brew install go

brew install nginx
brew install mongodb
brew install redis
brew install sqlite
brew install rabbitmq
brew install jenkins


brew install iperf3



brew install XXXX
brew install XXXX
brew install XXXX
brew install XXXX
brew install XXXX
brew install XXXX
brew install XXXX



```


## brew cask install:



### 必装软件:

```

brew cask install iterm2    

brew cask install cakebrew

brew cask install atom
brew cask install brackets

brew cask install shadowsocksx       # VPN客户端

brew cask install svnx              # SVN客户端
brew cask install filezilla         # FTP下载工具

brew cask install dockertoolbox
brew cask install virtualbox

brew cask install java       # java 8

brew cask install bilibili

brew cask install macdown            # markdown 编辑器
brew cask install things             # todo list
brew cask install evernote

brew cask install snippet-edit

brew cask install alfred
brew cask install XXXX
brew cask install XXXX
brew cask install XXXX
brew cask install XXXX




```



### 常用操作:


```


brew cask install --force   # cask确实不能检查更新，强制安装 来更新应用
brew cask alfred link


brew cask uninstall 软件名 卸载通过 Homebrew Cask 安装的软件
brew cask search 列出所有可以被安装的软件，当然你也可以直接前往上文提供的 Homebrew Cask 搜索。
brew cask search google 这里是查找所有与 google 有关的软件，google 关键词可以自行替换
brew cask info 软件名 查找相关软件的信息
brew cask cleanup 删除 Homebrew Cask 下载的包
brew cask list 列出通过 Homebrew Cask 安装的包
brew cask update 更新 Homebrew Cask

```


## 参考:

- [文档](http://sspai.com/32857)
