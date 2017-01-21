# Hieroの起動
1. <a href="https://github.com/kojima/libgdx-hiero-bitmapfont">libgdx-hiero-bitmapfont</a>プロジェクトをgit cloneまたは、ZIPダウンロードする (ZIPは<a href="https://github.com/kojima/libgdx-hiero-bitmapfont/archive/master.zip">ここ</a>からダウンロードできます)。
2. git cloneしたプロジェクト、またはZIPダウンロード後に展開したプロジェクト中の**tools**フォルダに移動します。
3. **runHiero.bat**をダブルクリックすると、Hieroが起動します (※ JAVA_HOME環境変数が適切に設定されている必要があります)。
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/launch_hiero.png?raw=true" height="320px" />

# ビットマップフォントの作成
1. ゲーム中で使用したいフォントを指定します:<br/>
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/select_font.png?raw=true" height="320px" /><br/>
2. ゲーム中で使用したい文字を追加します (下の画像では、「ス」「コ」「ア」「点」の4文字を新たに追加しています):<br/>
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/add_additional_characters.png?raw=true" height="320px" /><br/>
3. ゲーム中で使用したいサイズを指定します (複数サイズのフォントを使用したい場合は、サイズ分だけビットマップフォントを作成する必要があります):<br/>
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/change_font_size.png?raw=true" height="320px" /><br/>
4. ビットマップフォントの画像アトラス(ビットマップフォントを並べた画像)のPage width(幅)とPage height(高さ)を設定します。<br/>
なるべく正方形になるようにし、Pageが1ページ収まるようにします。但し、1ページあたりのサイズが大きくなりすぎる場合は、複数ページに分けます:<br/>
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/change_image_dimensions.png?raw=true" height="320px" /><br/>
5. **File** > **Save BMFont files (text)...**をクリックして、セットアップしたビットマップファイルを保存します:<br/>
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/save_bitmap_font.png?raw=true" height="320px" /><br/>
6. 保存先には、libGDXゲームプロジェクト内の**assets**フォルダを指定します:<br/>
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/save_fnt_file_to_assets_folder.png?raw=true" height="320px" /><br/>
7. assetsフォルダ内に、以下のようなビットマップファイルが作成されます (下の画像の場合は、"meiryo_ui.fnt"と、"meiryo_ui.png"が作成されています):<br/>
<img src="https://github.com/kojima/libgdx-hiero-bitmapfont/blob/master/screenshots/bitmap_font_files.png?raw=true" height="320px" /><br/>


