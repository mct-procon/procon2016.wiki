# 推奨動作環境  
 * Windows 7 以降  
 * 800MB以上のメモリの空き容量
 * 1024 × 768 ぐらいのディスプレイサイズ
 * Core 2 Duo 以降のCPU

# 開発環境  
 * Visual Studio 2015, 2017 Preview 4-5  
 * C# 6.0 with .Net over 4.5 
 * OpenCV 3.1 (内蔵) 

# 説明 
スキャナのプロジェクトです．300DPIの解像度の画像以上が好ましいです．  

#使い方  
*未更新*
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
*未更新*  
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
|　  └ Caption.xaml - キャプションのボタンのデザイン  
└ Pages  
　   ├ Choose_Acceralator.xaml -　アクセラレータページのデザイン  
　   ├ Choose_Acceralator.xaml.cs - アクセラレータページの処理  
　   ├ LoadImageFile.xaml - イメージ選択ページのデザイン  
 　  ├ LoadImageFile.xaml.cs - イメージ選択ページの処理  
　   ├ Main_FilterWindow.xaml - HSVフィルタリングの選択ページのデザイン  
　   ├　Main_FilterWindow.xaml.cs - HSVフィルタリングの選択ページの処理(HSVフィルタリングのコードも含む)  
　   ├ Main_ScannerWindow.xaml - スキャンページのデザイン  
　   └ Main_ScannerWindow.xaml.cs - スキャンページの処理(輪郭取得，輪郭の直線化のコードも含む)  