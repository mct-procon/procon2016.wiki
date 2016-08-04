#構想
をメモします。データ構造はまだ適当。  
  
#「データ構造」(イメージ）  
<pre>
class NodePoly : public Poly {  
private:  
	NodePoly *left_child, *right_child; 
	bool is_piece;  
	～略～  
};  
</pre>  
    
ピースも枠も多角形。  
  
<pre>
class Solver {  
private:  
	～中略～  
	NodePoly node_poly[300];  
	int poly_num;  
	bool is_root[300];  
	～略～  
};  
</pre>  
  
#「はめる貪欲アルゴリズム」  
２つの多角形を引数として、「結合度のMax, 結合度Maxなくっつけ方」を返す.  
これを用いて、結合度が最も高くなる２つの多角形(A, B)を見つける.  
２つの多角形(A, B)をグループ化し、一つの多角形を作成する.  
これを結合不可能になるまで繰り返す。  
最後に、解答を表示する。  
  
  
#「コメンタリー」  
・実装コストがくっそ高そう  
・ポインター嫌い＞＜  
・探索ベースにするならseparate_polyとかの実装もほしいよね  
・自動でdeleteしてくれる動的確保がめちゃくちゃほしいなーと思ったり。  
  
  
「構造イメージ図」  
  
①  
最初  
NodePoly[0]   -> Null  
NodePoly[1]   -> Null  
…  
NodePoly[n-1] -> Null  
  
②  
多角形((0, 1), 2)  
多角形(3, 4)  
多角形5  
というグループ状態の場合  
  
<pre>
NodePoly[8] -NodePoly[6] -NodePoly[0] -> Null  
            |            |  
            |            -NodePoly[1] -> Null  
            |  
            -NodePoly[2] -> Null  
                
NodePoly[7] -NodePoly[3] -> Null  
            |  
            -NodePoly[4] -> Null  
                           
NodePoly[5] -> Null  
</pre>
    
③
操作対象（5, 7, 8の識別方法）  
isroot[9] = {false, false, false, false, false, true, false, true, true};  
  