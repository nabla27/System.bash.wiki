### 最新ファイル

System.bash/System_ver3

### パスの設定

各shファイル(main.sh, display.sh, subfield.sh, menu.sh, ...) 内の先頭に記述されている変数 PATH_ をこの System_ver3 が存在するパスに設定する必要がある。<br>
例えば、homeディレクトリ内のユーザー名"default"内にSystem_ver3を置いているとき、<br>
PATH_="/home/default/System_ver3"<br>
とパスを設定する。<br>

### 実行方法

$ bash main.sh

### 操作説明

"w", "s"  : カーソルの上下移動<br>
"q"       : ディレクトリの階層を一つ戻る<br>
"e"       : ひとつ前の操作時のディレクトリに戻る<br>
"a"       : キャンセル<br>
"d"       : 選択する<br>
":"       : コマンドラインモード<br>
"r"       : メニューを表示<br>

### 各ファイルの説明

main.sh >>> このファイルを直接実行する。このファイル内でdisplay.shやsubfield.shの実行(mode)の切り替えを行う。<br>
display.sh >>> カレントディレクトリを表示するファイル。ディレクトリもしくはファイルに矢印を合わせて"d"を押すと選択画面(subfield.sh)に切り替わる。<br>
subfield.sh >>> 選択したファイルに対して行う処理の選択画面を描写するファイル。"a"で戻る。<br>
menu.sh >>> メニュー画面。displayモードから"r"で移動できる。コマンド検索,ファイル検索,ブックマークなどの機能がある。<br>
<br>
TMP_folder/direct_list.txt >>> カレントディレクトリの一覧を一時記憶しておくファイル。<br>
TMP_folder/mode.txt >>> 現在のモード(display, subfield, ...)を記憶しておくファイル。これを読み取りshファイルを切り替える。<br>
TMP_folder/pwd.txt >>> カレントディレクトリを記憶しておくファイル。<br>
TMP_folder/show_file.txt >>> 実際に画面に描写させられるファイル。direct_list.txtを元に生成される。<br>
TMP_folder/tmp_pwd.txt >>> ディレクトリの移動履歴を保存。前のディレクトリに戻る際に参照される。<br>
TMP_folder/search_file.txt >>> menuモードでのファイル検索を表示する中間ファイル。<br>
<br>
List/list_d >>> ディレクトリ選択時の選択画面。<br>
List/list_f >>> ファイル選択時の選択画面。<br>
List/list_menu >>> メニューモードの表示画面。<br>
List/CMD.list/cmd.bash >>> bashのコマンド一覧。<br>
List/Trash_Boxf >>> rmで削除されたファイルが圧縮されて集められるゴミ箱。<br>
List/Trash_Boxd >>> rmで削除されたディレクトリが圧縮されて集められるゴミ箱。<br>

### 今後の方針

menu.sh > ファイル検索で、拡張子検索の追加<br>
subfield.sh > rename機能の追加<br>
menu.sh > ファイル検索中の進捗%の表示<br>
sh > 矢印キーでもカーソル操作できるようにする<br>
sh > ファイルの表示可能数を増やす<br>
display.sh > 数字入力でもディレクトリ移動できるようにする<br>
subfield.sh -> display.sh > カーソルのnumを記憶<br>
menu.sh > ファイル検索で特定のパス名を除外する機能を追加<br>
menu.sh > ファイル検索で、複数キーワードを指定して検索する機能を追加<br>
display.sh > ファイル一覧でピリオドとファイル名の間に空白を入れる<br>









