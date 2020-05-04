# 雑多な設定など

## Emacs
### 設定ファイル
ウェブを見るとEmacsの設定ファイルは ~/.emacs とか ~/.emacs.el とか  
~/.emacs.d/init.el など色々な情報がありますがどれでもよいようです．  
昔は ~/.emacs.d/init.el は無かったので，これが最近のトレンド？

### 日本語入力(mozc)
```
$ sudo apt install emacs-mozc emacs-mozc-bin
```
して
```
(require 'mozc)
(set-language-environment "Japanese")
(setq default-input-method "japanese-mozc")
(prefer-coding-system 'utf-8)
```
を設定ファイルに追記すればOK．

### テーマ設定
最近のEmacsはカラーテーマを使えるようです．（昔は色々と自分で設定を・・・）  
```
(load-theme 'manoj-dark t)
```
のように設定ファイルに追記すればOKです．  

使えるテーマは例えば以下で見つけられます．  
- https://aoe-tk.hatenablog.com/entry/20130210/1360506829
- https://pawelbx.github.io/emacs-theme-gallery/


## プログラミング用フォント
デフォルトのターミナルのフォントが見づらいという人はフォントを変えましょう．  
Rictyというフォントがプログラミングに最適という人がいるようなので，それを  
使ってみましょう．インストールは  
```
$ sudo apt install fonts-ricty-diminished
```
すればOKです．
設定は各アプリケーションで適宜．例えば  
- LXTerminal  
	編集→設定→スタイルで「Ricty Diminished Regular」などを選ぶ．
- Emacs  
	```
	(add-to-list 'default-frame-alist '(font . "Ricty Diminished-12"))
	```
	などを設定ファイルに追記．

## Python
/user/local/chikyuに置いてあるAnacondaというPython distributionは以下のように  
インストールすることができます．

```
$ sh /usr/local/chikyu/Anaconda3-2020.02-Linux-x86_64.sh
```

その後は（英語の）指示通りに（基本的に全てそのままEnter）すればOK．

なおシステムのデフォルトのPythonは（結構古い）version 2.7ですが，ここでインストール  
されるのはPythonは3.7です．  
現在の主流はバージョン3系列に移っていますので，これから勉強するのであれば3.xが  
オススメです．(2.7はそのうちサポートが切れるので)  
