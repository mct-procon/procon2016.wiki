#概要
松江高専が高専プロコン27人力部門「三重の魅力がミエますか？」に向けて開発をしたgitのリポジトリです．  
**現在，未整備で，非常にいろいろとわかりづらい状況となっています．何週間かかけて整備・ドキュメント作成をしたいと思いますので，見たい！という方は**（多分いないんだろうけど）**気長にお待ちください．**

#注意事項
 * このクソースコードに対しての誹謗中傷は結構ですが，**チームメンバに対しての誹謗中傷はおやめください．**
 * まだ整備していませんが，MIT Licenseになると思います．
 * もしかしたら整備・ドキュメント作成を挫折してしまう可能性があるかもしれません．ご了承ください．（その時はごめんなさい）
  
#コーディング規約  
##１．クラス名は大文字始まり、関数名と変数名は小文字始まりにします。  
  
```naming_rules.cpp
class Poly {}  
void marge();  
int ckp;  
```
  
##２．長い関数名と長い変数名は、アンダースコアでつなげ、各単語の先頭は小文字にします。  
  
```long_name_of_function.cpp
void is_uruu();  
void poly_ishit();  
int piece_length;  
```
  
##３．長いクラス名は大文字でつなげます。  
  
```long_name_of_class.cpp
class PolyScanner {}  
```
    
##４．多角形に関するクラスの名前はPoly～にします。  
関数も同様です。例をあげます。
(細かいところは適当です)  

```
typedef vector<Point> Poly;
Poly marge_poly (Poly p, Poly q, int a, int b);
bool is_regal_poly (int put_poly_id);
class PolyScanner {}
```