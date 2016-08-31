# C++ の template の XcodeML 化について

## 基本方針
* template の実体化前の姿（つまりソースコードに書かれたままの姿）について：
  *  Clang AST の表現方針をなるべくそのまま活用して、 XcodeML の declarations (globalDeclarations) の構造に変換して、ソースコード逆変換に備える。
* template の実体化後の姿（つまりその翻訳単位で具体的なテンプレートパラメータを与えた後の姿）について：
  * Clang AST にその情報が別途存在するのでそれを活用して、 XcodeML に templateInstances という新セクションを準備して、そこに declarations や symbols を並べる。
  * declarations 中に出現する各種の式の型は type= 属性を付加するが、この type には具象型（テンプレートパラメータを含まない型）がつくはずなので、そこに現れる型名は typeTable (現状のとおり、翻訳単位全体で唯一の typeTable) に載せる。
  * また、 templateInstances セクションの中身はバックエンドエンジンが編集して変更することもありうるので、逆変換時にはこの中身をもソースコードに復元する必要がある。これは、前者（つまりもともとの template そのもの）をソースに復元した上で、後者（templateInstances の中身）を「templateの特殊化」の形で復元する。

## すでに分かっている注意事項
* template の特殊化をおこなうと、その定義はリンク時に唯一でなければならない（内容が一致しているものが複数あってもよい、という意味での ODR 例外をうけることがなくなるので、本当の意味で唯一でなければならない）という問題が発生する。
  →これは、 gcc (clang にもある) の attribute の weak 属性をつけることで解消される。

## 実体化前の姿の表現について
* template パラメータは変数宣言の型部分に現れる。現状での declarations での変数宣言は型を type= 属性で表現しているので、
  template パラメータを意味する記法が新たに必要になりそう。

