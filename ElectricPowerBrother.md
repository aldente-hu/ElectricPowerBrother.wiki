独自に計測した電力量データをごにょごにょするために作ってみました．が，対象は電力量データには限られないと思います．

MainProcedure.exe がメインのプログラムになります．MainProcedure.exeと同じディレクトリに config.xml というXMLを置いて下さい．また，各タスクに必要なdllは，MainProcedure.exe と同じディレクトリに plugins ディレクトリを用意して，その中に格納して下さい．

## config.xml ファイルの中身
ルート要素はElectricPowerになります．名前空間は特に考慮していません．その下にTasks要素とValues要素があります。中身は空であっても、それぞれの要素が存在しないとNullReferenceExceptionで落ちるはずです(0.4.0現在)。

### Values要素
ヘルパなどに与える変数を設定します。たとえば、gnuplotのバイナリへのパスを与えるのに使っています(というか、そのために設けた仕様だったかもしれない)。記述は以下のようになります。

    <Values>
      <Helpers.Gnuplot BinaryPath="～\bin\gnuplot.exe" />
    </Values>

### Tasks要素

この中に各タスク(プラグインに対応？)を記述していきます．

各タスクの要素名は，プラグインのクラス名に対応しています(名前空間の冒頭のHirosakiUniversity.Aldente.ElectricPowerBrother.は省略)．Dll属性でdllの名前を与えます．

その下には，1つ以上のConfig要素が含まれます．Config要素には，プラグインの設定が記述されます．Interval属性は全てのプラグインに共通ですが，それ以外の属性／要素は各プラグインの説明を参照して下さい．

以下に極めて簡単な例を与えます．

    <?xml version="1.0"?>
    <ElectricPower>
      <Tasks>
        <TenkiChecker.AmedasTemperatureWatcher Dll="TenkiChecker">
          <Config Url="http://www.tenki.jp/amedas/2/5/31461.html" Interval="240" />
        </TenkiChecker.AmedasTemperatureWatcher>
      </Tasks>
    </ElectircPower>


## データベース

少しずつMySQL対応を進めています(0.4.0時点)。現在の仕様は以下のようになっています。

* MainProcedureの.exe.configには、SQLiteのファイル名と、MySQLのプロファイル(サーバアドレスやユーザ名など)を記述できるようになっている。
* 各タスクの名前がMySQLを含んでいれば、MySQLのデータベースを使用する。そうでなければSQLiteを使用する。
