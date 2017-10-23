# TornadoとSQLAlchemy
TornadoはDjangoのようなフルスタックのフレームワークではない。そのため、自分で必要な機能をインストールしなければならない。ORMもその一つであり、TornadoではSQLAlchemyを使うことが多いようである。そこで、本プロジェクトでもSQLAlchemyを使用するので、調べたことについて以下にまとめる。

## インストール方法
インストールはpipを用いて行います。  
`pip install sqlalchemy`  

以下のページが参考。
* [テーブル作成とデータの追加](http://symfoware.blog68.fc2.com/blog-entry-1373.html)

## テーブル作成
* http://qiita.com/petitviolet/items/e03c67794c4e335b6706#3-3  
* http://tell-k.github.io/pyconjp2012/  
* http://wiki.liris.org/article/python_intro/python03  


最初にsqlalchemy.create_engine(url)でエンジンを作成する。エンジンが、実際のデータベースやDBAPIにアクセスするための足場となる。その次に、`Base = sqlalchemy.ext.declarative.declarative_base()`でBaseを作る。このBaseを用いて、テーブルの作成や削除を行っていく。また、テーブルはclassで定義する。このときBaseと紐づけるために、クラスを定義するときに継承でBaseを指定する。そして、Base.metadata.create_all(engine)で、engineで指定したデータベースにBaseで定義されたモデルから生成されたCREATE文でテーブルを作成する。  

## データの追加方法
データを追加するにはセッションを使う。セッションはデータベースとの対話を担当している。データはいったんセッションに保存しておき、適切なタイミングでデータベースに書きだす。データベースにデータを追加する流れは以下の通り：    
1. セッションを作成  
2. セッションにデータを追加  
3. セッションをコミットして、追加したデータをデータベース書き込み。  

参考  
* http://omake.accense.com/static/doc-ja/sqlalchemy/session.html

## データの検索
* [検索1](http://symfoware.blog68.fc2.com/blog-entry-1374.html)
* [検索2](http://symfoware.blog68.fc2.com/blog-entry-1375.html)

基本的なfilter操作方法
* http://manuelmax.tumblr.com/post/289720781/common-filter-operators-sqlalchemy

## テーブルの関係定義
公式サイト参考。  
[公式サイトのリレーションシップ](http://docs.sqlalchemy.org/en/rel_0_9/orm/basic_relationships.html)  
[日本語のrelationship情報](http://omake.accense.com/static/doc-ja/sqlalchemy/mappers.html#id23)
http://seesaawiki.jp/w/kurt0027/d/python%20sqlalchemy%A4%CD%A4%BF  

### 一対多
Parent内からchildren = sqlalchemy.orm.relationship('Child(クラス名)')を定義すると、ParentからChildに関係が張られる。Parentのインスタンスparentを使って、parent.childrenで子供をとってこれる。  

また、children = sqlalchemy.orm.relationship('Child(クラス名)', backref='parent(参照に使用する名前)')を定義することで、ChildからParentに関係が張られる。Childのインスタンスchildから、child.parentで親をとってこれる。backrefが無いと、parent属性が存在しないので、親はオブジェクトをとってこれない。

### 多対多
基本は一対多と同じだが、関連テーブルを定義する必要がある。おそらく、関連テーブルを用いて、多対多の関係を2つの一対多関係に分割している。


## レコードの存在チェック
sqlalchemy.sql.existsを使うと簡単。  
以下参考
* http://stackoverflow.com/questions/6587879/how-to-elegantly-check-the-existence-of-an-object-instance-variable-and-simultan
* http://stackoverflow.com/questions/7646173/sqlalchemy-exists-for-query

## SQLAlchemyを使っているプロジェクトで参考になりそうなもの
モデルにメソッドを定義して、コントローラの処理を軽くしているように思われる。
* https://github.com/renalreg/radar/tree/80846fd6a64c67c59fd3bfba10f2a7175827133b
* https://github.com/B1aZer/ImInIt/blob/72661a119099436d05aeccd042f471346ec20187/application/models.py

## SQLAlchemy全体の参考
* http://yuku-tech.hatenablog.com/entry/20110723/1311387822
* http://qiita.com/takada-at/items/9f008e8f394235b72c6e

## SQLAlchemyのコードをHandlerからModelに移すときに参考になりそうなサイト
* https://github.com/calou/qt-psymot/tree/18c4e38c08e55c3ba5e4b1d7743e7f2590a0639d/app/db
* https://github.com/icoxfog417/nippou/blob/master/nippou_app/logic/nippou_api.py

## SQLAlchemyとSingleton
* https://gist.github.com/dmitric/2185742