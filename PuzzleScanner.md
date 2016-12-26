# 推奨動作環境  
 * Windows 7 以降  
 * 800MB以上のメモリの空き容量
 * 1024 × 768 ぐらいのディスプレイサイズ
 * Core 2 Duo 以降のCPU

# 開発環境  
 * Visual Studio 2015, 2017 Preview 4-5, RC   
 * C# 6.0 with .Net over 4.5  
 * OpenCV 3.1 (内蔵)   

# 説明 
画像からベクタ図形を抽出するスキャナのプロジェクトです．150DPIの解像度の画像以上が好ましいです．  

#使い方  
1. OpenCLを使うか設定
2. 枠の読み取り画像を選択
3. 適当なHSVフィルタリングの値を指定する
4. 誤認識の図形や周りの正方形をチェックで外す
5. ピースの読み取り画像を選択
6. 適当なHSVフィルタリングの値を指定する
7. 誤認識の図形をチェックで外す
8. result.txtに結果が出力されます
  
---
4・7の画面でShotボタンを押すと，画面に出ている視覚的な結果を保存することができます．大きさは表示倍率に依存します．

#Project Directory
suzuki-dev/PuzzleScaner/PuzzleScanner  
├ App.config - 気にしない  
├ App.xaml - 気にしない  
├ App.xaml.cs - 気にしない  
├ MainWindow.xaml - ウィンドウデザイン  
├ MainWindow.xaml.cs - ウィンドウの処理  
├ PuzzleScanner.csproj - プロジェクトのデータ  
├ packages.config - NuGetのパッケージデータ  
//Folder//  
├ Properties - 気にしない  
├ Styles  
│   ├ NormalControls.xaml - コントロールのデザイン  
│   └ Caption.xaml - キャプションのボタンのデザイン  
├ Pages  
│   ├ Start.xaml -　アクセラレータ・モード選択ページのデザイン  
│   ├ Start.xaml.cs - アクセラレータ・モード選択ページの処理  
│   ├ NewOverall.xaml - マルチ画像モードのページのデザイン  
│   ├ NewOverall.xaml.cs - マルチ画像モードのページの処理  
│   ├ LoadImageFile.xaml - イメージ選択ページのデザイン  
│   ├ LoadImageFile.xaml.cs - イメージ選択ページの処理  
│   ├ Filter.xaml - HSVフィルタリングの選択ページのデザイン  
│   ├　Filter.xaml.cs - HSVフィルタリングの選択ページの処理(HSVフィルタリングのコードも含む)  
│   ├ Scanner.xaml - スキャンページのデザイン  
│   └ Scanner.xaml.cs - スキャンページの処理(輪郭取得，輪郭の直線化のコードも含む)  
├ Controls  
│   ├ FilterPage.xaml - マルチ画像用のHSVフィルタリングの選択ページのデザイン  
│   ├ FilterPage.xaml.cs - マルチ画像用のHSVフィルタリングの選択ページの処理  
│   ├ ScannerPage.xaml - マルチ画像用のスキャンページのデザイン  
│   ├ ScannerPage.xaml.cs - マルチ画像用のスキャンページの処理  
│   ├ ImageListItemControl.xaml - マルチ画像用のイメージのリストの中のコントロールのデザイン  
│   ├ ImageListItemControl.xaml.cs - マルチ画像用のイメージのリストの中のコントロールの処理  
│   ├ PageInterface.cs - マルチ画像用の画像の保持データ（ImageListItemControl，処理ウィザードの状態，画像の生データ，画像の持っているウィザードページ）  
│   ├ PanoramaPage.cs - [NOT USED]マルチ画像用のパノラマ画像の保持データ(複数の画像から一つのパノラマ画像を作成することができる．  
│   └ PanoramaCreater.cs - マルチ画像用のパノラマ画像を作成するための静的なメソッドたち．  
├ CustomControl  
│   ├ PolygonListedItem.xaml - 認識された図形のリストボックスの中のコントロールのデザイン  
│   └　PolygonListedItem.xaml.cs - 認識された図形のリストボックスの中のコントロールの処理  
└ Utils  
　   ├ ExtClasses.cs - RingBufferとResultPolygonDataクラスを含む．  
　   ├ LINQExtensions.cs  - List<List<T>>をList<T>に変換する静的メソッドを含む．  
　   └ ParallelExtensions.cs - IEnumerableを非同期にSelect・ForEachする静的メソッドを含む．  