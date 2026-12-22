# CTC教育サービス

## AI ペアプログラミング 事前準備ガイド

### ■対象コース

本ページでは以下のコースが対象となります。

| 項目                                                         |
| ------------------------------------------------------------ |
| [AI ペアプログラミング入門](https://www.school.ctc-g.co.jp/course/NE301.html) |
| [AI ペアプログラミング実践](https://www.school.ctc-g.co.jp/course/NE302.html) |



### ■ご準備いただくもの

1. **RDP接続確認手順（※重要※）**

   演習ではリモートデスクトップ接続(RDP)を利用します。受講するPC環境からアクセスできるか確認をお願いします。

   > ※以下のキャプチャはWindows11の画面を掲載しています。

   a.Windowsのスタートメニューから「**リモート**」と検索し、「**リモートデスクトップ接続**」を選択します。

   <img src="./icon/rdp01.png" alt="rdp01" width="350pix"> 

   

    b.リモートデスクトップ接続画面に「**4.215.201.10**」と入力し、接続をクリックします。

   <img src="./icon/rdp02.png" alt="rdp02" width="400pix">　

   

   c.「**資格情報を入力してください**」と画面表示されます。これでRDP接続の確認は完了となります。

   　そのまま、画面を閉じてください。

   　<img src="./icon/rdp03.png" alt="rdp03" width="400pix">

   > ※ユーザー名とパスワードの入力、サインインする必要はありません。
   >
   > ※上記画面が表示されたことにより、RDP接続が出来ていることになります。

   

   **【RDP接続が上手くいかない場合】**

   RDP接続時にエラーが表示される場合があります。

   <img src="./icon/rdperror0.png" alt="rdperror0" width="500pix">　

   

   接続できない原因はいくつかあります。よくあるトラブルシュートは以下の通りです。

   | 項目                                                         | 詳細                                                         |
   | ------------------------------------------------------------ | ------------------------------------------------------------ |
   | <img src="./icon/Network.png" width="80pix">　<br>**ネットワークの変更** | 会社のネットワークからアクセスした場合、RDP接続を禁止する設定がファイヤーウォール等に<br />行われている可能性があります。別のネットワークから接続可能な場合、そちらからお試ししてご受講ください。 |
   | <img src="./icon/securepc.png" alt="securepc" width="80pix">　 <br>**使用するPC変更** | 会社貸与のPCでは、RDP接続が出来ない設定が行われている場合があります。<br />ご自身でお持ちのPCなど、他のPCからアクセスできるかお試しください。 |
   | <img src="./icon/VPN.png" alt="VPN" width="80pix">　 <br>**VPNの停止** | 業務で使用しているPCのVPNソフトが起動しているため、接続できない可能性があります。<br />VPNソフトを停止してお試しください。 |

   上記の対処でも接続できない、またはご用意できない場合もございます。

   その場合、AzureにはWebブラウザから仮想マシンにアクセスする機能でご提供することも可能です。

   弊社側で事前に準備する必要がございます。お手数ですが、**「受講案内メール」へのご返信**または**弊社の担当営業**へご連絡ください。

   なお、お客様にご準備いただくものはございません。受講当日はそのままご参加ください。

   ------


2. **Cursorにアカウントを登録する（※重要※）**

   演習ではAIコードエディター「**Cursor**」を使用します。事前にアカウントを作成してください。

   > ※登録には**個人のメールアドレス**（個人スマホや個人PCのメールアドレス）をご使用ください。
   >
   > ※会社のメールアドレスはご使用にならないようお願いいたします。
   >
   > ※**個人PC**、**スマホ**などで作業してください。
   >
   > ※新しくメールアドレスを取得したい方は、**下記「新しくメールアドレスを取得したい方へ」の手順でMicrosoftアカウントを作成してから、こちらの手順にお戻りください。**

   ① 「[https://cursor.com/](https://cursor.com/)」にアクセスします。
   
   　「Welcome to Cursor」の画面が表示されます。画面下部の「**サインアップ**」をクリックします。

   <img src="./icon/CursorSignUp-1.png" alt="CursorSignUp-1" width="500pix">

   ② サインアップ画面が表示されます。
   
   　以下の必要項目を入力し「**続行**」をクリックします。

   | 項目 | 説明 |
   | :--- | :--- |
   | **名** | 名（ファーストネーム）を入力してください。 |
   | **姓** | 姓（ラストネーム）を入力してください。 |
   | **メールアドレス** | 個人のメールアドレスを入力してください。 |

   <img src="./icon/CursorSignUp-2.png" alt="CursorSignUp-2" width="400pix">

   ③ パスワード設定画面が表示されます。
   
   　「**パスワードを作成**」欄にパスワードを入力し、「**続行**」をクリックします。
   　または、「メール認証コードで続行」をクリックしてください。

   <img src="./icon/CursorSignUp-3.png" alt="CursorSignUp-3" width="400pix">

   ④ 登録したメールアドレス宛に確認コードが送信されます。
   
   　メールボックスを確認し、届いた6桁の確認コードを入力してください。

   <img src="./icon/CursorSignUp-4.png" alt="CursorSignUp-4" width="400pix">

   ⑤ 電話番号の入力画面が表示されます。
   
   　個人のスマホの電話番号を入力し、「**認証コードを送信**」をクリックします。
   
   　SMSで届いた認証コードを入力してください。

   > ※SMS料金が発生する場合があります。

   <img src="./icon/CursorSignUp-5.png" alt="CursorSignUp-5" width="400pix">

   ⑥ 「Customize Your Experience」画面が表示されます。
   
   　使用用途やロールを選択し「**Continue**」をクリックします。スキップする場合は「**Maybe Later**」をクリックします。

   <img src="./icon/CursorSignUp-6.png" alt="CursorSignUp-6" width="400pix">

   ⑦ 「Start your Pro plan to continue」画面が表示されます。
   
   　有料プランへのアップグレードを促す画面です。「**Skip for now**」をクリックしてください。

   <img src="./icon/CursorSignUp-7.png" alt="CursorSignUp-7" width="400pix">

   ⑧ 「Data Sharing」画面が表示されます。
   
   　データ共有の設定画面です。トグルをオフにし、「**Continue**」をクリックしてください。

   > ※「Share Data」のトグルはオフ（灰色）にすることを推奨します。

   <img src="./icon/CursorSignUp-8.png" alt="CursorSignUp-8" width="400pix">

   ⑨ 「Review Settings」画面が表示されます。
   
   　外部サービスとの連携設定画面です。今回は連携不要のため、「**Continue**」をクリックしてください。

   <img src="./icon/CursorSignUp-9.png" alt="CursorSignUp-9" width="400pix">

   以上でCursorアカウントの登録は完了です。

   ------

   **【メールアドレスをお持ちでない方・新しくメールアドレスを取得したい方へ】**
   Microsoftアカウントを作成することで、無料でメールアドレス（Outlook）を取得できます。
   以下の手順を参考にメールアドレスをご用意ください。

   > ※既に個人のメールアドレスをお持ちの方は、この手順は不要です。

   a. Microsoftアカウント（[https://account.microsoft.com/](https://account.microsoft.com/)）へアクセスします。

   b. 画面中央にある「**サインイン**」をクリックします。

   <img src="./icon/MicrosoftAccount1.png" alt="MicrosoftAccount1" width="450pix">

   c. サインイン画面で「**アカウントをお持ちではない場合、作成できます。**」をクリックします。

   <img src="./icon/MicrosoftAccount2.png" alt="MicrosoftAccount2" width="350pix">

   d. アカウントの作成画面で「**新しいメールアドレスを取得**」を選択します。

   | 項目 | 詳細 |
   | ---- | ---- |
   | **新しいメールアドレスを取得** | Microsoftアカウントとメールアドレスを取得することが可能です。<br>ドメインは「outlook.com」「outlook.jp」「hotmail.com」から選択できます。 |

   <img src="./icon/MicrosoftAccount3.png" alt="MicrosoftAccount3" width="350pix">

   e. パスワードを入力します。

   > ※パスワードを忘れた場合、ご自身で再設定する必要がございます。

   <img src="./icon/MicrosoftAccount4.png" alt="MicrosoftAccount4" width="350pix">

   f. 「**ロボットでないことを証明するためにクイズに回答してください。**」と表示されます。画面に従ってパズルを解いてください。

   > ※パズルは複数パターンあります。

   <img src="./icon/MicrosoftAccount5.png" alt="MicrosoftAccount5" width="350pix">

   g. Microsoftアカウントの作成が完了し、ホーム画面が表示されます。取得したメールアドレスをCursorの登録にご使用ください。

   <img src="./icon/MicrosoftAccount6.png" alt="MicrosoftAccount6" width="500pix">

   ------

------

事前準備は終了となります。お忙しいところ、ご協力いただき誠にありがとうございます。

何かご不明な点がございましたら、「受講案内メール」または弊社の「担当営業」、「担当講師」へお気軽にお申し付けください。

受講当日、お会いできることを心よりお待ちしております。