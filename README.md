# XamDataChart: LineSeries に凡例を表示するサンプル

XamDataChart の LineSeries に対応する凡例 (Legend) を表示するサンプルです。
`Legend` コントロールを配置し、`XamDataChart.Legend` プロパティでバインドします。凡例に表示される名前は、LineSeries の `Title` で決まります。

詳しい解説は、KB 記事「[XamDataChart: LineSeries に凡例を表示するサンプル](https://kb.jp.infragistics.com/?p=6653)」を参照してください。

## ポイント

- [MainWindow.xaml](Sample/MainWindow.xaml): `XamDataChart.Legend` に `Legend` を指定し、`LineSeries` に `Title` を設定しています。
- [MainWindow.xaml.cs](Sample/MainWindow.xaml.cs): 年ごとの売上のダミーデータを作り、`DataContext` に設定します。
- [SalesInfo.cs](Sample/SalesInfo.cs): グラフのデータ項目 (年と売上) のクラスです。

## 実行方法

Visual Studio でソリューション `Sample.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 で、Infragistics WPF 20.2 のアセンブリ (`InfragisticsWPF4.Controls.Charts.XamDataChart.v20.2` など) を参照しています。リポジトリにはアセンブリを含めていないので、Infragistics WPF をインストールしてから参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
