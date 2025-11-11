Python'da PLY kullanarak keywordleri, identifierları, commentları, conditionları, loopları ve operationları bulunduran 'programlama dili'.  
Compiler Design dersinde compiler için ilk aşama olan Lexer kısmı.    

Python ve PLY yüklü olmalı. 3 tane test ekledim çalıştırmak için  
```
with open('test3.lang', 'r', encoding='utf-8') as f:
    lexer.input(f.read())
```
Kısmında sadece isim değiştirerek deneyebilirsiniz ya da kendi testinizi de ekleyebilirsiniz.
