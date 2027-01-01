# Privacy Policy / プライバシーポリシー（simpleMIDIController）

最終更新日 / Last updated: 2027-01-01  
連絡先 / Contact: [support@hakaru.net](mailto:support@hakaru.net)

---

## 日本語

### 1. 収集する情報
**simpleMIDIController** の利用にアカウントは必要なく、氏名・連絡先・位置情報の入力も求めません。設定やMIDIデータを開発者に送信することはありません。利用統計は、許可した場合だけ送信します（「4. 利用統計」）。  
広告SDKは使用しません。他社のアプリやWebサイトをまたいだ追跡や、データの販売も行いません。

MyApps または PRO を含むバージョンでは、利用者の操作に応じて Google や Apple のサービスに接続します。詳しくは「5. MyApps と外部サービス」「6. PRO の購入」をご覧ください。

### 2. MIDI通信とBluetooth
本アプリは、仮想MIDI、Bluetooth MIDI、USB MIDI で接続したアプリや機器とMIDIメッセージを送受信します。MIDI 2.0 Property Exchange に対応した機器とは、パラメータ名や音色名などの情報もやり取りします。開発者がこれらのデータを受け取ることはありません。

Bluetooth は MIDI 機器の検出と接続にだけ使用します。そのため、iOS/iPadOS が Bluetooth へのアクセス許可を求めることがあります。

MIDI Learn を含むバージョンでは、割り当て先を選ぶと、有効なCCを受信するか、キャンセルまたは画面を閉じるまで、選択したMIDI入力を受信します。割り当てたCC番号は端末内の設定に保存します。

### 3. 端末内のデータ保存
次の情報を端末内に保存します。これらの内容を開発者に送信することはありません。

- CC番号、名前、MIDIチャンネルなどの設定
- プリセット、XYパッドの割り当て、プログラムボタン、出力先の設定
- MIDIの接続とメッセージに関する診断ログ

利用統計を許可した場合や MyApps の一覧を更新した場合は、Firebase も識別子などを端末内に保存します。

### 4. 利用統計（任意）
1.1.0 以降のアプリ本体では、初回起動時に許可した場合だけ利用統計を送信します。利用者数と利用頻度の把握のため、Google Analytics for Firebase が起動、セッション、インストール識別子、端末・アプリ情報、おおよその地域、技術的な診断情報を処理します。広告やトラッキングには使いません。MIDIメッセージ、接続機器名、プリセットは含めません。1.0.1 以前と AUv3 拡張には利用統計の機能はありません。

「設定」→「プライバシー」で「利用統計を送信する」をオフにすると、新たな収集が止まります。すべての機能を引き続き使えます。送信済みのデータは自動で削除されません。Google アナリティクスの保存期間は、イベントが2か月、利用者単位のデータが最後の利用から14か月です。集計済みのレポートはさらに長く残る場合があります。

### 5. MyApps と外部サービス
MyApps は、設定画面の下部から開発者のアプリの紹介動画を見られる機能です。MyApps を開くと、アプリに同梱された一覧を表示します。次の操作をしたときは他社のサービスに接続し、接続先は通信に伴ってIPアドレスを受け取ります。

- **動画の一覧を更新したとき**: 確認画面で同意すると、Google の Firebase Remote Config に接続します。利用統計を許可している場合は、MyApps を開いたときに確認なしで更新します。利用統計をオフにした場合も、アプリを終了するまでは同じ動作が続くことがあります。Firebase は本アプリ用に作成したインストールIDを使用し、国、言語、タイムゾーン、OSのバージョン、アプリの識別子などの情報を受け取ります。その後アプリを終了するまでは、MyApps を開いたときに再び更新を確認することがあります。インストールIDは開発者が削除を依頼するまで Firebase に保持され、依頼後180日以内に Firebase のシステムから削除されます。
- **動画を再生したとき**: YouTube のプライバシー強化モードで動画を読み込みます。YouTube は再生のリクエストとアプリの識別子を受け取ります。プレーヤーを閉じた後に、Cookie やWebサイトのデータは残りません。
- **App Store のリンクを開いたとき**: リンクにはキャンペーン名が含まれ、開発者は Apple から集計済みの統計を受け取ります。利用者を特定する情報は含みません。

これらのサービスに、アプリの設定やMIDIデータを送信することはありません。MyApps を使わなくても、MIDIの機能はすべて利用できます。

各サービスでの取り扱いは、[Firebase のプライバシー情報](https://firebase.google.com/support/privacy)、[Google プライバシーポリシー](https://policies.google.com/privacy?hl=ja)(YouTube を含む)、[Apple のプライバシーポリシー](https://www.apple.com/jp/legal/privacy/)をご覧ください。

### 6. PRO の購入
PRO の購入は Apple が処理します。本アプリは Apple の StoreKit を使い、購入の確認と復元、および有料版アプリの購入履歴の確認を行います。購入履歴を開発者に送信することはなく、支払い情報を受け取ることもありません。

### 7. お子様のプライバシー
13歳未満のお子様を含め、個人情報の入力を求めることはありません。利用統計と MyApps は、すべての利用者で同じように動作します。

### 8. お問い合わせ（ユーザーが送信する情報）
ユーザーがメール等でお問い合わせを行った場合、当該お問い合わせに含まれる情報（メール本文等）を受領します。  
受領した情報は **サポート対応の目的に限り**使用します。データに関するご質問や削除のご相談も、上記の連絡先で受け付けます。メールアドレスだけでは、該当するインストールを特定できない場合があります。

### 9. 改定
本ポリシーは必要に応じて改定されます。改定後は本ページにて公表します。

---

## English

### 1. Information We Collect
**simpleMIDIController** does not require an account or ask for your name, contact details or location. It does not send your settings or MIDI data to the developer. Usage statistics are shared only if you allow it (see "4. Usage Statistics").  
The app does not use advertising SDKs. We do not track you across other companies' apps and websites, and we do not sell your data.

Versions that include MyApps or PRO connect to Google or Apple services when you use certain features. See "5. MyApps and Third-Party Services" and "6. PRO Purchases".

### 2. MIDI Communication and Bluetooth
The app exchanges MIDI messages with the apps and devices you connect through virtual MIDI, Bluetooth MIDI or USB MIDI. Devices that support MIDI 2.0 Property Exchange can also exchange information such as parameter and program names. The developer does not receive this data.

Bluetooth is used only to discover and connect to MIDI devices. iOS/iPadOS may request Bluetooth permission for this purpose.

In versions that include MIDI Learn, selecting a control makes the app listen to the selected MIDI input until it receives a valid CC, you cancel, or you leave the screen. The assigned CC number is saved in your settings on the device.

### 3. Data Stored on Your Device
The app stores the following on your device and does not send its contents to the developer:

- Settings such as CC numbers, names and the MIDI channel
- Presets, XY pad assignments, program buttons and output preferences
- Diagnostic logs about MIDI connections and messages

If you allow usage statistics or update the MyApps list, Firebase also stores identifiers and related data on your device.

### 4. Usage Statistics (Optional)
From version 1.1.0, the standalone app asks on first launch before sharing usage statistics. If you allow it, Google Analytics for Firebase processes launches, sessions, installation identifiers, device and app details, approximate region and technical diagnostics to measure active use. We do not use this data for advertising or tracking. MIDI messages, names of connected devices and presets are not included. Versions through 1.0.1 and the AUv3 extension do not use Analytics.

Turn off Share usage statistics under Settings → Privacy to stop new collection without losing any features. This does not erase past data. Google Analytics retains event data for 2 months and user-level data for 14 months from the last activity. Aggregate reports may persist longer.

### 5. MyApps and Third-Party Services
MyApps, at the bottom of Settings, shows videos about the developer's apps. Opening it displays a list included with the app. The following actions connect to other companies' services, which receive your IP address as part of the connection:

- **Updating the video list**: After you confirm, the app contacts Google's Firebase Remote Config. If you allow usage statistics, opening MyApps updates the list without asking again. After you turn them off, this may continue until you quit the app. Firebase uses an installation ID created for this app and receives information such as your country, language, time zone, OS version and app identifier. Until you quit the app, opening MyApps again may check for another update. Firebase keeps the installation ID until we request its deletion, and then removes it from its systems within 180 days.
- **Playing a video**: The video loads from YouTube in its privacy-enhanced mode. YouTube receives the request and the app's identifier. The player does not keep cookies or website data after it closes.
- **Opening an App Store link**: The link includes a campaign name so that Apple can give us combined statistics. It does not include anything that identifies you.

The app does not send your settings or MIDI data to these services. You can use all MIDI features without using MyApps.

For how each service handles data, see the [Firebase privacy information](https://firebase.google.com/support/privacy), the [Google Privacy Policy](https://policies.google.com/privacy), which also covers YouTube, and the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

### 6. PRO Purchases
Apple processes purchases of PRO. The app uses Apple's StoreKit to verify and restore purchases, and to check whether you purchased the paid version of the app. It does not send your purchase history to the developer or receive your payment details.

### 7. Children's Privacy
The app does not ask anyone, including children under 13, for personal information. Usage statistics and MyApps work the same way for all users.

### 8. Contact (Information You Send)
If you choose to contact us (e.g., via email), we will receive the information you send, and we will use it **only for support purposes**. You can also use the contact address above to ask about or request deletion of data. We may be unable to locate a specific installation from an email address alone.

### 9. Changes to This Policy
We may update this policy from time to time. The latest version will be posted on this page.
