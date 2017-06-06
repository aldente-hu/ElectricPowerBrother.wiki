MainProcedureのプラグインとして使うことができます。タスクには次のものを用意しています(0.4.0現在)。

## TenkiChecker(.MySQL).AmedasTemperatureWatcher

Urlパラメータで、データの取得先を指定します。ただし、www.tenki.jpの現在の地点別ビューにのみ対応しています。

## TenkiChecker(.MySQL).TemperatureCsvGenerator

パラメータは、CommentOutHeader、UseDateHeader、Destinationの3つです。Destinationは必須になります。

## TenkiChecker(.MySQL).TemperatureXmlGenerator

パラメータは、OneDayとDestinationの2つで、Destinationは必須です。OneDayは何だったか忘れましたｗ