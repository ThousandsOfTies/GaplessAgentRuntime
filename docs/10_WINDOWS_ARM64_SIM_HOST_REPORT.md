# Windows on ArmでのLinux Sim Host検証

2026-12-05に、Snapdragon X Plus搭載のWindows 11 Home ARM64 PCで、AArch64 LinuxのGPIOアプリをGARから配置し、WebPanelで操作する経路を検証した。**WSL 2では、ブラウザーの入力からLinuxアプリの出力が画面に戻るまで確認できた。** VirtualBoxはこのPCでゲストOSの起動まで到達せず、VMware Workstationはホスト要件の調査で対象外と判断した。

## 実行環境ごとの結果

| 方式 | このPCでの結果 |
| --- | --- |
| VirtualBox 7.2.22 ＋ Vagrant 2.4.9 | Ubuntu 24.04のARM64 boxを取得し、ARM仮想マシンの作成と電源投入に成功した。起動から1時間以上経過してもシリアルログはUEFIの開始メッセージまでで、SSHは応答しなかった。 |
| VMware Workstation Pro | Windowsホストの要件はx86-64のIntel／AMD CPU。このWindows ARM64 PCへのインストール試験は実施していない。ARMゲストを実行できるVMware FusionはApple Silicon Mac向け。 |
| WSL 2 3.0.5 ＋ Ubuntu 24.04 | AArch64のカスタムカーネルで起動。GARからSSH接続し、`gpio-sim`、Web Bridge、サンプルアプリを実動作で確認した。 |

OracleはWindows ARM64ホスト対応を実験的機能としている。同じVirtualBoxバージョンとSnapdragon X系で、UEFI初期化が極端に遅くなる事例が報告されている。この検証でも仮想マシンの処理カウンターは増え続けたが、起動完了は観測できなかった。単一PCでの結果であり、別のARM64機種やVirtualBoxバージョンには一般化しない。 [Oracleのリリースノート](https://docs.oracle.com/en/virtualization/virtualbox/7.2/relnotes/relnotes-rn-features.html) · [VirtualBoxの起動不具合報告](https://github.com/VirtualBox/virtualbox/issues/344) · [VMware公式FAQ](https://www.vmware.com/docs/desktop-hypervisor-faqs#page=2)

## WSL 2でどこまでネイティブに動くか

| 層 | 実行されるものと検証範囲 |
| --- | --- |
| CPU・バイナリ | WindowsホストもゲストもArm64。サンプルはAArch64向けELF64としてビルドし、配置先で `readelf -h` の `Class: ELF64` と `Machine: AArch64` を確認した。このアプリの命令セットはホストCPUと同じで、x86バイナリの変換は不要。 |
| Linux ABI・カーネル | Ubuntuのユーザー空間は、Hyper-Vが管理する軽量VMのLinuxカーネル上で動く。アプリのLinuxシステムコールとGPIOの `ioctl` は、そのカーネルが処理する。今回のカーネルは `6.18.58.1-microsoft-standard-WSL2-garsim+`。 |
| GPIOデバイス | `CONFIG_GPIO_SIM=y` のカーネルがconfigfsから仮想チップを作成する。アプリは実機と同じLinux GPIOキャラクターデバイスAPIで `/dev/gpiochip0` を開く。入力のプル状態をBridgeが変更し、出力の状態をBridgeが読み取る。 |
| ボードとタイミング | 検証対象はLinuxユーザー空間のGPIO処理、アプリの状態変化、Bridgeとの結合。ボード固有のGPIOコントローラー、ピンの電圧や電気特性、BSP／ドライバー、実機の割り込み遅延は別途実機で確認する。今回、性能やリアルタイム性の比較は実施していない。 |

ここでいうネイティブは **AArch64のLinuxバイナリとLinuxのカーネルAPIをそのまま使える**という意味。Ubuntuは管理VM内で動き、ボード上の周辺機器はカーネル内のシミュレーターが受け持つ。 [MicrosoftのWSL 2アーキテクチャ解説](https://learn.microsoft.com/windows/wsl/compare-versions) · [Linuxのgpio-sim仕様](https://docs.kernel.org/admin-guide/gpio/gpio-sim.html)

## WSL 2での実測

1. Ubuntu 24.04で `uname -m` が `aarch64` を返すことを確認した。標準カーネルでは `CONFIG_GPIO_SIM` が無効だったため、既存のカスタムカーネルと対応するモジュールVHDを `.wslconfig` で指定した。この設定は同じWindowsユーザーの全WSL 2ディストリビューションに適用される。 [MicrosoftのWSL設定資料](https://learn.microsoft.com/windows/wsl/wsl-config)
2. GARの `ssh_remote` runtimeをUbuntuへ接続し、`gar sim gpio check` で組み込みの `gpio-sim` とconfigfsを確認した。初回に `/dev/gpiochip0` が空の通常ファイルとして残ったため、WSL側のsystemdドロップインで、カーネルが公開するmajor／minor番号に基づくキャラクターデバイスをサービス起動後に作成した。サービスの再起動後もデバイスを読み取れることを確認した。
3. BridgeからGPIO 17を切り替え、アプリ配置前に `gpioget gpiochip0 17` が **`0 → 1 → 0`** を返すことを確認した。
4. gar-toolsのCサンプル `gpio_led_button` をソース変更なしでビルドし、GARからdeployした。GPIO 17をボタン入力、GPIO 18をLED出力として割り当てた。GAR診断で配置済みビルドと実行中ビルドのIDが一致した。 [検証に使用したCサンプル](https://github.com/ThousandsOfTies/gar-tools/blob/3f3c07c3f422b75f81093f7fde91fba63803a312/targets/linux-device/runtime/test/gpio_led_button.c)
5. Windowsのブラウザーでループバック上のWebPanelを開き、GPIO 17を2回操作した。1回目にアプリのjournalへ `Button pressed → LED ON`、2回目に `Button pressed → LED OFF` が記録された。画面のGPIO 18も、点灯を維持する状態から、サンプルの通常動作である点滅へ戻った。

検証した信号の経路は **WebPanel → WebSocket → GAR Bridge → gpio-simのGPIO 17 → アプリ → GPIO 18 → Bridge → WebPanel**。WSLの起動・停止はWindows側で管理した。今回のGAR checkoutではWSL専用のSim Host controllerは未実装で、ホスト管理の診断はprovider未設定を返す。SSH経由のruntimeとアプリのbuild／deploy／start、Bridgeの入出力はこの構成で確認済み。 [GARのシミュレーション仕様](06_SIMULATION.md)

検証時のGARは `104ea386380212ce1a8174291c0fd678cc3feb6d`、gar-toolsは `3f3c07c3f422b75f81093f7fde91fba63803a312`。

## WSL 2への外部I/O接続

GPIOの検証ではカーネル内の仮想デバイスを使った。外部機器を使う場合は、USB機器をUSB/IPでLinuxに渡す経路と、Windowsで取り込んだ映像やシリアルデータをネットワーク経由で渡す経路を選べる。

| I/O | 接続経路と確認点 |
| --- | --- |
| HDMI入力 | HDMI映像源 → USB UVCキャプチャ → `usbipd-win` → WSLの `/dev/videoN`。LinuxアプリはV4L2で読み取る。Windows側でUVCキャプチャを開き、アプリが対応するネットワーク映像としてWSLへ送る方法もある。解像度、フレームレート、遅延は機器ごとに測定する。 [MicrosoftのUSB接続資料](https://learn.microsoft.com/windows/wsl/connect-usb) · [MicrosoftのUVCキャプチャ資料](https://learn.microsoft.com/windows/win32/medfound/audio-video-capture-in-media-foundation) |
| HDMI出力 | WSLgのLinux GUIまたはWindowsのブラウザーでWebPanelを開き、Windowsに接続した外部モニターへ表示する。物理端子と表示モードはWindowsが管理する。組み込みボードのHDMIコントローラー、出力タイミング、コネクターの制御は対象ボードで検証する。 [MicrosoftのWSLg資料](https://learn.microsoft.com/windows/wsl/tutorials/gui-apps) |
| SDI入力・出力 | 入力はSDI→HDMI変換器からUSBキャプチャへ接続できる。出力はWindowsのHDMI出力からHDMI→SDI変換器へ接続できる。SDIの同期やタイムコードをアプリで扱う場合は、専用機器の対応機種、ホストOS／CPUのドライバー、SDKを確認する。 [Blackmagic Desktop Videoマニュアル](https://documents.blackmagicdesign.com/UserManuals/DesktopVideoManual.pdf) |
| UART入出力 | USB–UARTアダプターを `usbipd-win` でWSLに接続し、Linuxアプリが `/dev/ttyUSB*` または `/dev/ttyACM*` から送受信する。実機の信号レベルとピン配置に合うアダプターを選び、TTLとRS-232を区別する。WindowsでCOMポートを開き、TCPなどでバイト列を渡す構成も取れる。 [MicrosoftのUSB接続資料](https://learn.microsoft.com/windows/wsl/connect-usb) |

このPCのカスタムカーネルでは、`modinfo` でUSB/IPの `vhci-hcd`、FTDI用の `ftdi_sio`、UVC用の `uvcvideo` が存在することを確認した。USB機器の接続と、HDMI・SDI・UARTの実信号の入出力は未検証。USB/IPでWSLに接続中の機器はWindows側から開けなくなる。 [MicrosoftのUSB接続資料](https://learn.microsoft.com/windows/wsl/connect-usb)

GAR Bridgeにはブラウザー映像を仮想カメラへ渡す経路があり、Linuxアプリは `/dev/videoN` として扱える。この経路に必要な `v4l2loopback` は検証時のWSLカーネル環境では見つからなかった。USBキャプチャを使う経路では、UVCデバイスとして認識できればアプリから直接読み取れる。
