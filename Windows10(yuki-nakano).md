# Windows10 2004調査レポート  

このレポートはWindows2004のアップデート内容を羅列し、  
その中で聞いたこともなかったWSLについて追及しました。  

---
* [WindowsSubsystemforLinux2](#WindowsSubsystemforLinux2)
* [簡易操作の機能強化](#簡易操作の機能強化)
* [Cortanaの機能強化](#Cortanaの機能強化)
* [言語に関する機能強化](#言語に関する機能強化)
* [その他の機能強化](#その他の機能強化)
* [歴代のWindowsバージョン](#歴代のWindowsバージョン)

---
## WindowsSubsystemforLinux2
仮想マシンを用いて本物のLinux環境を構築することができる  
WSL1が廃止されるわけではなくWSL2との併存になり、Plan 9 from Bell Labsというファイル共有プロトコルを用いてWSL1との互換性は確保されています。  
WSL1との違いは、仮想マシン上でLinuxカーネルを実行することにより、本物のLinux環境を作ることができ、
Linux上ではWindowsとは違うIPアドレスになります。  
また、本物Linuxカーネルを実行することにより、フル互換状態のLinuxを実行させることができます。
![wi-wsl2_01](https://user-images.githubusercontent.com/66341045/92016984-1152cf00-ed8e-11ea-8e8e-b1193bb4097d.png)

* Linuxとは  
macOSやWindowsOSと同じくコンピューターを管理するためのソフトウェアの一種です。
主にITサービスのサーバーを稼働させるためのOSとして利用されていて、CUI上でのコマンド入力を行い操作します  。
また、CUIでの操作ということもあり、コンピューター本体のスペックが低くても稼働します。
オープンソースなのでコストがかからない反面、サポートを受けられない。 

Hyper-V
> Microsoftが提供している、サーバー仮想化を行うための機能の名称である。2008年6月にリリースされた。  
[weblio](https://www.weblio.jp/content/Hyper-V)


## 簡易操作の機能強化
* マウスカーソル速度が設定アプリから変更可能に  
* テキストカーソルの視認性の向上  
　テキストカーソルに色を付けれる
* 拡大鏡使用中に読み上げ機能を利用可能に  
* 視線制御に関する機能の強化  
>Windows 視線制御では、視線追跡テクノロジを活用して、  
マウス ポインターの操作、スクリーン キーボードでの入力、  
音声合成によるコミュニケーションを行うことができます。  
[Microsoftサポート 視線制御](https://support.microsoft.com/ja-jp/help/4511874/windows-10-eye-control-troubleshooting-guide)



## Cortanaの機能強化
>Cortana は、個人の生産性を高める Microsoft のアシスタントです。時間を節約し、最も重要なことに集中できるように手助けをします。  
開始するには、タスク バーで、[Cortana] アイコンを選択します。何を話したらよいかわからない場合は、「何ができますか?」と尋ねてみてください。  
[Microsoftサポート Cortana](https://support.microsoft.com/ja-jp/help/17214/cortana-what-is)

* セキュリティー強化に伴い音楽再生などができなくなる  
* Cortanaウィンドウの移動


## 言語に関する機能強化
* 音声入力で多くの言語をサポート
* 現在の言語の確認が容易になった
* 日本語 IME の機能強化  
　予測候補ウィンドウのキー ナビゲーションにおける上矢印キーの問題の修正  
　キーの割り当て設定が見つかりやすくなった  
　候補ウィンドウや設定などのユーザーインタフェイスの刷新
* 韓国語 IME の更新


## その他の機能強化
* 更新にかかる時間の短縮  
　三年前から80％短縮され16分に
* Bluetoothのペアリング処理の高速化
* 電卓　最前面に固定で表示
* 顔文字　バージョン1903で初めて導入され、今回は数が増えた
* メモ帳の機能強化  
　テキストの拡大縮小など
* 通知設定の機能強化　特定のアプリの通知を無効にしたりなど
* サイイン時にアプリを再起動
* 設定ページに情報の追加  
　複数のオプション機能を一度に選択しインストールできる
* タスクマネージャーの機能強化
* 仮想デスクトップの名前の変更  
* タスクマネージャーの機能強化  
　GPUの温度表示の追加  
　個々のディスクの種類をパフォーマンスタブのディスクノードに一覧表示できるようになった  
* Windows サンドボックスの機能強化  
　構成ファイルのサポート  
　マイクのサポート
>サンドボックスは Microsoft が提供している、隔離された環境で  
安全にアプリを動作する事ができる軽量のデスクトップ環境になります。  
[seブログ](https://soma-engineering.com/desktop/windows10/what-is-windows-sandbox/2019/06/15/#Windows)  


## 歴代のWindowsバージョン
|osのバージョン   　      |  年数      |
|  :----:                |   ----     |
|Windows1.0              |1985年  11月|
|Windows2.0              |1987年  12月|
|Windows3.0              |1993年  7月|
|Windows3.1              |1993年  7月|
|Windows95　             |1995年  8月|
|WindowsNT　             |1996年  8月|
|Windows98　             |1998年  6月|
|windows2000Professional |2000年  2月|
|WindowsMe               |2000年  9月|
|WindowsSever2003        |2003年  4月|
|WindowsVista            |2007年  1月|
|WindowsServer2008       |2008年  2月|
|Windows7                |2009年  10月|
|WindowsServer2012       |2012年  9月|
|Windows8                |2012年  10月|
|Windows10               |2015年  7月|  

* Windows発売前のOSはMS-DOS
* Windows95発表前  
Windowsという名前だがOSではなくMS-DOS上で動かしていた  
CUIでコマンドを打ち込んでプログラムを起動していた
* Windows95以降  
GUIが改善されマウスでの操作が可能に
Windows95には標準でインターネットに接続するための機能とWEBブラウザが搭載していたり、周辺機器の接続設定が容易にできるようになった。
* WindowsNTは事務処理とServer向けとして開発された

---

## 感想
調査前はなぜわざわざGUIであるWindows上でCUIのOSを動かすのかわからなかったのですが、
Linux上でしか動かないソフトウェアをWindowsが起動されている状態で使えることに意味があるんだと思いました。
調査している中で無料で使えて、リセットが効く環境という解釈になり納得しました。


---

《参考ＵＲＬ》  
[4thsight.xyz](https://4thsight.xyz/15985#%E3%83%9E%E3%82%A6%E3%82%B9%E3%82%AB%E3%83%BC%E3%82%BD%E3%83%AB%E9%80%9F%E5%BA%A6%E3%81%8C%E8%A8%AD%E5%AE%9A%E3%82%A2%E3%83%97%E3%83%AA%E3%81%8B%E3%82%89%E5%A4%89%E6%9B%B4%E5%8F%AF%E8%83%BD%E3%81%AB)  
[WPTeq ](https://wpteq.org/windows/post-61021/)  
[ “What’s new for IT pros in Windows 10, version 2004”](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/what-s-new-for-it-pros-in-windows-10-version-2004/ba-p/1419764)   
[上記サイトの翻訳サイト](https://blogs.windows.com/japan/2020/06/05/what-s-new-for-it-pros-in-windows-10-version-2004/#access)  
[atmarkit](https://www.atmarkit.co.jp/ait/articles/1906/14/news019.html)