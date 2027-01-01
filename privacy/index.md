# Privacy Policy / プライバシーポリシー（simpleMIDIController）

最終更新日 / Last updated: 2027-01-01  
連絡先 / Contact: [support@hakaru.net](mailto:support@hakaru.net)

---

## 日本語

### 1. 収集する情報
**simpleMIDIController** の利用にアカウントは必要なく、氏名・連絡先・位置情報の入力も求めません。設定、MIDIデータ、利用状況を開発者に送信することはありません。  
広告SDKや、アプリの利用状況を記録する解析サービスは使用しません。他社のアプリやWebサイトをまたいだ追跡や、データの販売も行いません。

MyApps または PRO を含むバージョンでは、利用者の操作に応じて Google や Apple のサービスに接続します。詳しくは「4. MyApps と外部サービス」「5. PRO の購入」をご覧ください。

### 2. MIDI通信とBluetooth
本アプリは、仮想MIDI、Bluetooth MIDI、USB MIDI で接続したアプリや機器とMIDIメッセージを送受信します。MIDI 2.0 Property Exchange に対応した機器とは、パラメータ名や音色名などの情報もやり取りします。開発者がこれらのデータを受け取ることはありません。

Bluetooth は MIDI 機器の検出と接続にだけ使用します。そのため、iOS/iPadOS が Bluetooth へのアクセス許可を求めることがあります。

MIDI Learn を含むバージョンでは、割り当て先を選ぶと、有効なCCを受信するか、キャンセルまたは画面を閉じるまで、選択したMIDI入力を受信します。割り当てたCC番号は端末内の設定に保存します。

### 3. 端末内のデータ保存
次の情報を端末内に保存します。開発者には送信しません。

- CC番号、名前、MIDIチャンネルなどの設定
- プリセット、XYパッドの割り当て、プログラムボタン、出力先の設定
- MIDIの接続とメッセージに関する診断ログ

### 4. MyApps と外部サービス
MyApps は、設定画面の下部から開発者のアプリの紹介動画を見られる機能です。MyApps を開くと、アプリに同梱された一覧を表示します。次の操作をしたときは他社のサービスに接続し、接続先は通信に伴ってIPアドレスを受け取ります。

- **動画の一覧を更新したとき**: 確認画面で同意すると、Google の Firebase Remote Config に接続します。Firebase は本アプリ用に作成したインストールIDを使用し、国、言語、タイムゾーン、OSのバージョン、アプリの識別子などの情報を受け取ります。その後アプリを終了するまでは、MyApps を開いたときに再び更新を確認することがあります。インストールIDは開発者が削除を依頼するまで Firebase に保持され、依頼後180日以内に Firebase のシステムから削除されます。
- **動画を再生したとき**: YouTube のプライバシー強化モードで動画を読み込みます。YouTube は再生のリクエストとアプリの識別子を受け取ります。プレーヤーを閉じた後に、Cookie やWebサイトのデータは残りません。
- **App Store のリンクを開いたとき**: リンクにはキャンペーン名が含まれ、開発者は Apple から集計済みの統計を受け取ります。利用者を特定する情報は含みません。

これらのサービスに、アプリの設定やMIDIデータを送信することはありません。MyApps を使わなくても、MIDIの機能はすべて利用できます。

各サービスでの取り扱いは、[Firebase のプライバシー情報](https://firebase.google.com/support/privacy)、[Google プライバシーポリシー](https://policies.google.com/privacy?hl=ja)(YouTube を含む)、[Apple のプライバシーポリシー](https://www.apple.com/jp/legal/privacy/)をご覧ください。

### 5. PRO の購入
PRO の購入は Apple が処理します。本アプリは Apple の StoreKit を使い、購入の確認と復元、および有料版アプリの購入履歴の確認を行います。購入履歴を開発者に送信することはなく、支払い情報を受け取ることもありません。

### 6. お子様のプライバシー
13歳未満のお子様を含め、個人情報の入力を求めることはありません。「4. MyApps と外部サービス」に記載した接続は、すべての利用者で同じように動作します。

### 7. お問い合わせ（ユーザーが送信する情報）
ユーザーがメール等でお問い合わせを行った場合、当該お問い合わせに含まれる情報（メール本文等）を受領します。  
受領した情報は **サポート対応の目的に限り**使用します。データに関するご質問や削除のご依頼も、上記の連絡先で受け付けます。

### 8. 改定
本ポリシーは必要に応じて改定されます。改定後は本ページにて公表します。

---

## English

### 1. Information We Collect
**simpleMIDIController** does not require an account or ask for your name, contact details or location. It does not send your settings, MIDI data or usage to the developer.  
The app does not use advertising SDKs or an analytics service that records how you use it. We do not track you across other companies' apps and websites, and we do not sell your data.

Versions that include MyApps or PRO connect to Google or Apple services when you use certain features. See "4. MyApps and Third-Party Services" and "5. PRO Purchases".

### 2. MIDI Communication and Bluetooth
The app exchanges MIDI messages with the apps and devices you connect through virtual MIDI, Bluetooth MIDI or USB MIDI. Devices that support MIDI 2.0 Property Exchange can also exchange information such as parameter and program names. The developer does not receive this data.

Bluetooth is used only to discover and connect to MIDI devices. iOS/iPadOS may request Bluetooth permission for this purpose.

In versions that include MIDI Learn, selecting a control makes the app listen to the selected MIDI input until it receives a valid CC, you cancel, or you leave the screen. The assigned CC number is saved in your settings on the device.

### 3. Data Stored on Your Device
The app stores the following on your device and does not send it to the developer:

- Settings such as CC numbers, names and the MIDI channel
- Presets, XY pad assignments, program buttons and output preferences
- Diagnostic logs about MIDI connections and messages

### 4. MyApps and Third-Party Services
MyApps, at the bottom of Settings, shows videos about the developer's apps. Opening it displays a list included with the app. The following actions connect to other companies' services, which receive your IP address as part of the connection:

- **Updating the video list**: After you confirm, the app contacts Google's Firebase Remote Config. Firebase uses an installation ID created for this app and receives information such as your country, language, time zone, OS version and app identifier. Until you quit the app, opening MyApps again may check for another update. Firebase keeps the installation ID until we request its deletion, and then removes it from its systems within 180 days.
- **Playing a video**: The video loads from YouTube in its privacy-enhanced mode. YouTube receives the request and the app's identifier. The player does not keep cookies or website data after it closes.
- **Opening an App Store link**: The link includes a campaign name so that Apple can give us combined statistics. It does not include anything that identifies you.

The app does not send your settings or MIDI data to these services. You can use all MIDI features without using MyApps.

For how each service handles data, see the [Firebase privacy information](https://firebase.google.com/support/privacy), the [Google Privacy Policy](https://policies.google.com/privacy), which also covers YouTube, and the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

### 5. PRO Purchases
Apple processes purchases of PRO. The app uses Apple's StoreKit to verify and restore purchases, and to check whether you purchased the paid version of the app. It does not send your purchase history to the developer or receive your payment details.

### 6. Children's Privacy
The app does not ask anyone, including children under 13, for personal information. The connections described in "4. MyApps and Third-Party Services" work the same way for all users.

### 7. Contact (Information You Send)
If you choose to contact us (e.g., via email), we will receive the information you send, and we will use it **only for support purposes**. You can also use the contact address above to ask about or request deletion of data.

### 8. Changes to This Policy
We may update this policy from time to time. The latest version will be posted on this page.
