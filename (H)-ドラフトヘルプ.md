ナレーション作成ヘルプ
# 📚 目次

<font size="4"><b>1. 準備</b></font>  
- 音声合成アプリの起動とピン止め
- 音声合成の基本設定（設定等>基本設定）

<font size="4"><b>2. 作成</b></font>  
- 読み上げるテキストの入力（スライドノート編集）
- 音声合成の実行（アニメーション生成）
- 合成した音声の確認（プレビュー）

<font size="4"><b>3. 調整</b></font>  
- 自然な読み上げにするための工夫
- 音声合成アプリの変更
- 声の変更
- 声や読み上げ方の雰囲気を調整
- 声の音量を調整
- 読み上げの余白時間の調整
- 読み仮名の調整（NarraMaker）
- 読み仮名の調整（音声合成アプリ辞書）
- イントネーションの調整（音声合成アプリ辞書）
- 音声を作り直す（キャッシュを使わない）
- クローズドキャプションの一時的な削除
- クローズドキャプションの ON/OFF 設定

<font size="4"><b>4. 小技</b></font>  
- クローズドキャプションで音声とは別な事を言う
- 音声にエコーをかける
- 複数の人が同時に話す・話を被せる

<font size="4"><b>5. 制作したプレゼンテーションの可搬性</b></font>  
- プレゼンテーションファイル(.pptx)に埋め込まれる情報
- コンピューター環境に依存する情報
- 音声合成のキャッシュファイル
- 音声合成のキャッシュファイルの復元

<font size="4"><b>6. 制限</b></font>  
- SharePoint/Teams上のプレゼンテーションファイル
- 読み取り専用モードのプレゼンテーションファイル


---
# 1. 準備
## 1.1 音声合成アプリの起動・ピン止め
音声ナレーションを作成するためには、音声合成アプリが起動している必要があります。また、音声合成の処理性能が落ちないように音声合成アブリのウィンドウが前面に出ている必要があります。

1. 音声合成アプリを起動
2. 音声合成アプリのウィンドウを **ピン止め**（前面に設定）

3. ウィンドウサイズを調整（必要に応じて小さくする）

<br><br>

> [!IMPORTANT]  
> - VOICEVOX系音声合成アブリは、他のウィンドウの背面にいるとCPU/GPUを優先的に使用できず、合成処理の性能が落ちてしまいます。

> [!NOTE]  
> - **■ ウィンドウを限りなく小さくしましょう ■**  
>   ウィンドウ枠を掴んで、ウィンドウサイズを限りなく小さくすることをお勧めします。  
> また、ピン止めした後は、ウィンドウを最小化しても性能が落ちないことが多いようです。

<br><br>

## 1.2 音声合成の基本設定

このプレゼンテーションファイルで、デフォルトで使用する **音声合成エンジン** や **音声合成モデル**、その他の調整項目を設定します。  


1. NarraMaker の設定画面を開きます（リボン [設定等] > [基本設定] ）  
    <img width="503" height="80" alt="ribbon_config" src="https://github.com/user-attachments/assets/4e906c63-b19c-46e7-8065-c69a0e81bcd4" />  

2. **音声合成エンジン** を選択      

3. **音声合成モデル** を選択 ... [変更]ボタン押下  

4. 必要に応じて話速などの調整項目を設定します  

5. **[保存]** ボタン を押します 

<br><br>

> [!WARNING]  
> - **[保存]** は、設定内容をプレゼンテーションの中に埋め込みます。プレゼンテーションファイルの保存は行いません。

> [!NOTE]  
> - 話速などの **調整項目** は、音声成合成アプリの設定項目を NarraMaker で入力できるようにしているものです。調整項目の説明は、音声合成アプリのヘルプで確認できます。  

<br><br>

# 2. 作成
## 2.1 読み上げるテキストの入力

1. スライドノートエディターを開きます ... リボンの **[スライドノート編集]** を押下  
    <img width="221" height="80" alt="ribbon_slide_note_editor" src="https://github.com/user-attachments/assets/93583279-a7e9-488f-901e-53c0f61bd06c" />    

2. 読み上げたい文章を入力します

3. **[保存]** ボタンを押下

<br><br>

> [!WARNING]  
> - **[保存]** は、テキストをスライドノートに埋め込みます。プレゼンテーションファイルの保存は行いません。

> [!NOTE]  
> - **[生成]** ボタンを押すと、保存とアニメーション生成が同時に実行されます。  
> - 右上の **[+] [-]** ボタンで文字サイスを変更できます。

<br><br>

## 2.2 音声合成の実行（アニメーション生成）
1. 音声生成ダイアログを開く ... リボン **[アニメーション生成]** を押下  
    <img width="221" height="80" alt="ribbon_generate_animation" src="https://github.com/user-attachments/assets/9bf92d28-ff66-48b9-af5c-f9943046ea31" />  

2. 音声合成を開始する ... オレンジ色の **[生成する]** ボタンを押下    

3. 進捗を眺めながら終わるのを待つ

> [!NOTE]  
> スライドノート内のテキストが音声合成済みの場合は、｢NarraMaker 音声生成｣ダイアログは表示されません。

## 2.3 合成した音声の確認（プレビュー）
- リボンの **[プレビュー]** を押すと生成した音声が再生されます。
- この音声はShスライドショーでも同じように再生されます。

> [!WARNING]  
> - 音声合成したスライドは、自動進行のスライドになります。
>  手動振興のスライドにしたい場合は `[#clock]` ディレクティブを追加して生成します。

> [!TIP]  
> - **音声合成アプリの画面を使用する**  
>   次のような場合は **音声合成アプリ** の画面で音声合成と視聴を行うと効率的です。  
>   - 大きなテキストの一部分だけを繰り返し視聴・調整したい  
>   - 音声合成モデルや話速などの調整を色々試したい  

<br><br>

# 3. 調整
## 3.1 自然な読み上げにするための工夫
合成された音声の息継ぎやイントネーションは、音声合成アプリによって違いがありますが、文章の書き方でも変わってきます。ここでは AivisSpeech を使った場合で説明します。
### (1) １行の文章を細切れにしない  
音声合成アプリは、与えられた文章からある程度の文脈を読み取り、抑揚やイントネーション、息継ぎを考慮します。そのため、同じ単語でも文章として読ませた場合と、単語だけを読ませた場合でイントネーションが変わることがあります。  
ですので、ある程度の長さを持った文章として読ませることで自然さが増します。  
- 自然になる例 (少し楽しそうに聞こえる)
  ```
  これから楽しい会議を始めます。
  ```
- 不自然になる例 (あまり楽しそうに聞こえない)
  ```
  これから楽しい会議を  
  始めます。
  ```

### (2) 行中ポインター・[#concat] の活用
上記では、ある程度の文章で与えることを推奨しましたが、説明中にアニメーションを動かすために、どうしても文章を区切らないといけないことがあります。その場合は、行中ポインター・[#concat] を活用します。  
- **行中ポインター** (例)  
  １行の文章として読まれ、ポインターは指定したタイミング動作します。
  ```  
  これから楽しい[#p]会議を[#p]始めます。
  ```
- **[#concat]** (例)  
  テキストは連結されて１行の文章として読まれます。 
  アニメーションは指定したタイミングで動作します。     
  ```  
  [#concat]
    これから楽しい
      [#show:楽しそうな図]
    会議を
      [#show:会議の図]
    始めます。
      [#show:始める感じの図]
  [#endConcat]
  ```  

### (3) 句読点の調整
- 句点「。」 ... 文章の終わりを示しますので、できるだけ指定しましょう。  
- 読点「、」 ... ほんの少し息継ぎのような間が入ります。  
スライド上では「。」のない箇条書きでも、ナレーションの文章で

### (4) 音声合成アプリの読み方＆アクセント辞書




## 3.2 音声合成アプリの変更
## 3.3 声の変更
## 3.4 声や読み上げ方の雰囲気を調整
## 3.5 声の音量を調整
## 3.6 読み上げの余白時間の調整
## 3.7 読み仮名の調整（NarraMaker）
> [!TIP]  
> 音声合成アプリが意図通りに読まない場合は、読み仮名を指定しましょう。 音声合成アプリには読み仮名機能があり、NarraMakerでも同じように読み仮名を指定できるようにしています。  
> 読み仮名の指定は `{クローズドキャプションのテキスト|読み仮名}` のように書きます。
>    ```
>    - {NarraMaker|ナラメーカー}
>    - {SDGs|エスディージーズ}
>    - {MAZDA|まつだ}
>    ```
<br/><br/>

## 3.8 読み仮名の調整（音声合成アプリ辞書）
## 3.9 イントネーションの調整（音声合成アプリ辞書）
## 3.10 音声を作り直す（キャッシュを使わない）
## 3.11 クローズドキャプションの一時的な削除
## 3.12クローズドキャプションの ON/OFF 設定

# 4. 小技
- クローズドキャプションで音声とは別な事を言う
- 音声にエコーをかける
- 複数の人が同時に話す・話を被せる

# 5. 制作したプレゼンテーションの可搬性
- プレゼンテーションファイル(.pptx)に埋め込まれる情報
- コンピューター環境に依存する情報
- 音声合成のキャッシュファイル
- 音声合成のキャッシュファイルの復元

# 6. 制限
- SharePoint/Teams上のプレゼンテーションファイル
- 読み取り専用モードのプレゼンテーションファイル

<img width="503" height="80" alt="ribbon_add_pointer" src="https://github.com/user-attachments/assets/b95f2c1d-4b6c-4af9-bfe4-e7b299883b25" />
<img width="503" height="80" alt="ribbon_cancellation_pointer" src="https://github.com/user-attachments/assets/9fecd169-7a5a-42e6-ac4f-94da12e6e4f4" />
<img width="503" height="80" alt="ribbon_delete_caption" src="https://github.com/user-attachments/assets/2e569948-2d1e-4fd6-ba09-6654c2554c73" />
<img width="503" height="80" alt="ribbon_filter" src="https://github.com/user-attachments/assets/91e85e87-97e2-4e5b-812e-dc734de64730" />
<img width="503" height="80" alt="ribbon_filter_text" src="https://github.com/user-attachments/assets/09eb2731-29c7-4852-b90c-e878bdea2317" />
<img width="222" height="80" alt="ribbon_fit_to_window" src="https://github.com/user-attachments/assets/98f1cfbb-0ef7-4da8-bb47-aa1ce9b47e30" />
<img width="503" height="80" alt="ribbon_generate_audio" src="https://github.com/user-attachments/assets/f9a67480-6598-44c4-9c11-f0e0cbd66593" />
<img width="503" height="80" alt="ribbon_group_pointer" src="https://github.com/user-attachments/assets/eb91790f-6665-4b7b-a20a-5b6961b65370" />
<img width="222" height="80" alt="ribbon_information" src="https://github.com/user-attachments/assets/0fb3a181-1450-4bed-af76-84543df1ace9" />
<img width="503" height="80" alt="ribbon_motion_paths" src="https://github.com/user-attachments/assets/2a3e6316-e651-4163-a7c7-5a78d1cb7797" />
<img width="222" height="80" alt="ribbon_output_data" src="https://github.com/user-attachments/assets/60ba2abd-4af1-4bb3-b448-b2dec138b591" />
<img width="222" height="80" alt="ribbon_output_movie" src="https://github.com/user-attachments/assets/79838295-df37-4fec-80ce-964dbcce5c89" />
<img width="221" height="80" alt="ribbon_preview" src="https://github.com/user-attachments/assets/2562b969-ff82-4550-a2f0-9752689c1e64" />
<img width="221" height="80" alt="ribbon_remove_animation" src="https://github.com/user-attachments/assets/b4078be4-7358-4cd3-b921-a6e8ffb2b2fa" />
<img width="503" height="80" alt="ribbon_rename" src="https://github.com/user-attachments/assets/4059bac6-de69-400b-a01b-1b9e1754c44d" />
<img width="503" height="80" alt="ribbon_reset_filter" src="https://github.com/user-attachments/assets/09450b45-d709-425e-b316-6c83f73271a3" />
<img width="503" height="80" alt="ribbon_shape_position" src="https://github.com/user-attachments/assets/0b18828f-c7a1-43d4-95f7-276fed98600c" />
<img width="503" height="80" alt="ribbon_show_names" src="https://github.com/user-attachments/assets/c395e7fb-e618-426a-866b-0f13238e309a" />
<img width="503" height="80" alt="ribbon_show_pointer_order" src="https://github.com/user-attachments/assets/9c2b3219-c8a2-4fc9-ae58-d8a6b861dfe5" />
<img width="222" height="80" alt="ribbon_show_work_window" src="https://github.com/user-attachments/assets/f03f5546-39aa-46d0-a1cb-fbc82877d63a" />
