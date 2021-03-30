# eduvm作成メモ
配布用の仮想マシンイメージ(eduvm)の作成メモです．

## OSインストール
Lubuntu-18.04をクリーンインストールする．  
デフォルトユーザーは以下の通り．  
```
Full Name: Hanako Chikyu
user: chikyu
pass: てきとうに
```

インストール後にとりあえずアップデートしておく．  
```
$ sudo apt update
$ sudo apt upgrade
```

## 開発環境インストール
```
$ sudo apt install name-of-package
```
でインストールしたもの
- build-essentials
- g++
- gfortran
- liblapack
- gnuplot
- emacs
- vim
- zsh
- tmux

（他にもあったかもしれません．）

## Atomインストール

たぶん以下の通り．
```
$ wget -qO - https://packagecloud.io/AtomEditor/atom/gpgkey | sudo apt-key add -
$ sudo sh -c 'echo "deb [arch=amd64] https://packagecloud.io/AtomEditor/atom/any/ any main" > /etc/apt/sources.list.d/atom.list'
$ sudo apt update
$ sudo apt install atom
```

## VSCodeインストール

たぶん以下の通り．
```
$ curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
$ sudo install -o root -g root -m 644 microsoft.gpg /etc/apt/trusted.gpg.d/
$ sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'
$ sudo apt install apt-transport-https
$ sudo apt update
$ sudo apt install code
```

## Python (Anaconda)
容量の関係でダウンロードしたファイルを
```
/usr/local/chikyu/Anaconda3-2020.02-Linux-x86_64.sh
```
に置いただけで別途インストールが必要です．これは64bit用のPython-3.7です．

## Virtualbox Guest Additions
メニューの「デバイス」→「Guest Additions CDイメージの挿入」とする．  
/mntにCDがマウントされた状態になるので
```
$ sudo sh /mnt/VBoxLinuxAdditions.run
```
すればOK．別途カーネルヘッダのインストールをしたかもしれません．  

なおVirtualbox-6.1.4付属のものはクリップボード共有にバグがあるので6.1.2を使いました．  

## 共有フォルダへのアクセス権限追加

```
$ sudo gpasswd -a chikyu vboxsf
```

しておく．

## 配布用イメージ作成
**必ず共有フォルダは無効にしておくこと!!!**

イメージのディスク容量削減のため不要なものを削除したりする．  
必要ないかもしれないですが，rootでログインして実行するために
```
sudo passwd root
```
でrootのパスワードを入力してrootログインを有効にする．

メニューの「入力」→「キーボード」→「Soft Keyboard」でCtrl-Alt-F1を入力し，コンソールからrootでログインして以下を実行．  

```
# remove unused packages and cache
$ apt autoremove
$ apt autoclean

# remove everything in home directory
$ rm -fr /home/chikyu/*
$ rm -fr /home/chikyu/.*
$ sudo -u chikyu cp /etc/skel/.* /home/chikyu   # 配布版ではこれを忘れていた

# compress disk image
$ dd if=/dev/zero of=zero bs=4k; \rm zero

# disable root
$ passwd -d root
$ passwd -l root

# make user account expired
$ passwd -d chikyu
$ passwd -e chikyu

# shutdown
$ shutdown -h now
```

以下はホストマシンで
```
$ VBoxManage modifyhd 仮想マシンイメージ名.vdi --compact
```
および
```
$ 7z a -tzip 配布用ファイル名.zip 仮想マシンイメージ名.vdi
```
で圧縮をかけた配布用zipファイルを作る．

- 参考
	- https://qiita.com/tsuchm/items/eb5aa4236996693492b4
	- https://qiita.com/developer-kikikaikai/items/7deaffd0c9b521e1366c

