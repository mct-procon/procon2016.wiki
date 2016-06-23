これはwikiといい，各々のプログラム，関数の説明を記述するのに適しています．
その際は，このページを編集するのではなく，新しくページを作ってから，記述してください．
  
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
    
##４．多角形に関するクラスの名前はPoly～にしましょう。  
関数も同様です。例をあげます。
(細かいところは適当です)  

```
typedef vector<Point> Poly;
Poly marge_poly (Poly p, Poly q, int a, int b);
bool is_regal_poly (int put_poly_id);
class PolyScanner {}
```