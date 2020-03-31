# 設計図

puで共有し, 細かい仕様等は随時追加していく.  
https://github.com/jpnykw/befunge-interpreter/blob/master/designs/overview.pu

# 処理フロー

今回はwasm甩インタプリタを提供するためI/Oは考慮しない.  

・コンパイラではなくインタプリタ形式である  
・ソースコードは文字列で入力されVector/Iteratorに分解される  
・stackからのO処理は随時行う  
・stackは最終的に返却される  

# コーディング規約
・命名規則はコンパイラに従いsnake_caseを用いる（全て小文字）  
・関数には副作用をもたせてはいけない  
・インデントはタブは使わずスペース2つ分  

# コミットメッセージ規約
・小文字で始める  
・過去形を用いない  
　(ex. addedではなくadd, fixedではなくfix)