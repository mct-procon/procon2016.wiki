# 環境 

 * Visual Studio 2015  
 * C# 6.0 with .Net over 4.5 
 * OpenCV(内蔵) 

# 説明 
スキャナのプロジェクトです．150DPIの解像度の画像以上が好ましいです．  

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
├
├
├
├
├
├
└Pages

