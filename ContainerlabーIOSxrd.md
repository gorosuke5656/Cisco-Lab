# Container-lab-IOS-XR<br>
### LastUpdate:2026/12/27<br>

### 参考サイト
#### Containerlab　Cisco IOS XRd<br>
https://containerlab.dev/manual/kinds/xrd/<br>
#### SRv6 L3VPNのconfig(IOS-XR)をコマンド/パケットを見ながら理解してみた<br>
https://qiita.com/gemunopedy/items/04c53dd2b11eca74165a<br>
#### IOS-XRでuSIDでSRv6-TEしてみた<br>
https://zenn.dev/nagayon/articles/eef8f02008e346<br>
#### よくわかるセグメントルーティング入門<br>
https://community.cisco.com/t5/%E3%83%93%E3%83%87%E3%82%AA-%E3%82%B5%E3%82%AF%E3%82%BB%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%8A%E3%83%BC-%E3%83%93%E3%83%87%E3%82%AA/%E3%82%88%E3%81%8F%E3%82%8F%E3%81%8B%E3%82%8B%E3%82%BB%E3%82%B0%E3%83%A1%E3%83%B3%E3%83%88%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E5%85%A5%E9%96%80-%E5%9F%BA%E7%A4%8E%E3%81%8B%E3%82%89%E3%81%9D%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF%E3%81%BE%E3%81%A7/ba-p/5367822
#### Interop Tokyo 2025 ShowNet Team Memberで学んだSRv6を基礎から丁寧に<br>
https://speakerdeck.com/miyukichi_ospf/interop-tokyo-2025-shownet-team-memberdexue-ndasrv6woji-chu-karading-zhu-ni


### １ Cisco IOS XRdについて
#### Cisco IOS XRdについて<br>
<img width="1395" height="725" alt="image" src="https://github.com/user-attachments/assets/48e6ab97-6069-4310-9a4f-91abf928df24" />


### 2 Cisco IOS XRdコンテナのインストール<br>
#### インストール手順<br>
<img width="1382" height="294" alt="image" src="https://github.com/user-attachments/assets/92c96a07-c99a-4aeb-8bc7-5a65a0800a26" />

##### (1)　ホスト側(Linux）上でCisco IOS XRd専用のパスを作成し、圧縮ファイルの内容を確認<br>
<img width="1390" height="683" alt="image" src="https://github.com/user-attachments/assets/ad8c2cde-b555-4040-88bf-596ec09acf97" />

##### (2)　tarコマンドで圧縮ファイルを展開<br>
##### (3)　展開終了後、docker loadコマンドでコンテナ化<br>
<img width="1389" height="622" alt="image" src="https://github.com/user-attachments/assets/1d59b419-b243-435e-9121-c993bb30fc93" />

##### (4)   docker imagesコマンドで確認<br>
<img width="1381" height="387" alt="image" src="https://github.com/user-attachments/assets/6b065fcc-74da-4a7c-9a5e-843994de5f73" />

###### 赤文字が今回展開されたイメージになります！<br>

### 3 Cisco IOS XRdコンテナイメージ起動及び確認<br>

###### XRd１台をとりあえず展開する<br>
<img width="1388" height="606" alt="image" src="https://github.com/user-attachments/assets/dad18265-66b6-44e7-8149-36c500c1561b" />

##### 参考：起動後のXRdにSSHでアクセスできない事象<br>
<img width="1395" height="658" alt="image" src="https://github.com/user-attachments/assets/acdc8570-b4fa-4ee8-a74f-c7febff3c16d" />

###### 以下のコマンドにより調査<br>
　(1) docker exec によるコンテナへのアクセス <br>
 Error response from daemon: <br>
 container aee9e3d0c6b919efa1b0743bcc5f0ac806e2a781ee2d0918ebffdc5225a43f22 is not running<br>
　(2) docker inspectによる起動エラーの確認<br>
 　特に重要なのは ExitCode=1<br>
   XRd内部の初期化処理や起動スクリプトなどでエラーが発生した可能性<br>
　(3)　docker ps -a によるコンテナ起動状態の確認<br>
 　　Exited (1) はコンテナが終了していることを示している<br>
　　 docker ps ではなく docker ps -a を使っているので、停止中のコンテナも表示されている<br>

<img width="1392" height="447" alt="image" src="https://github.com/user-attachments/assets/dca68adc-ae08-4b65-830a-96f3ea5e6d84" />

<img width="1386" height="671" alt="image" src="https://github.com/user-attachments/assets/44958c2b-9312-41d8-8e2c-2ca6459ff74e" />

 <img width="1396" height="392" alt="image" src="https://github.com/user-attachments/assets/c9519ef4-3d1d-437c-b954-d8a3e071d98a" />

<img width="1387" height="664" alt="image" src="https://github.com/user-attachments/assets/f2a43b41-db1d-4da1-bc55-1224cff17b29" />

###### 起動確認後、docker psコマンドで状態を確認！<br>
<img width="1390" height="446" alt="image" src="https://github.com/user-attachments/assets/6d285d8b-e2f5-46b8-9aa4-a2e528c0ecf3" />

###### 起動後、SSHでxRdコンテナにアクセス！！<br>
<img width="1385" height="659" alt="image" src="https://github.com/user-attachments/assets/2a83bb79-95ff-4d8e-b061-ee8a3fb8bcec" />


###### IOS-XRdコンテナ停止時における注意<br>
<img width="1587" height="611" alt="image" src="https://github.com/user-attachments/assets/bd0001ab-9ac8-41a8-8487-1b4111b84868" />

### 4 Cisco IOS XRの基本的な使い方<br>

#### 参考サイト<br>
　IOS XR CLI 入門<br>
　https://qiita.com/takamasa272/items/bf49253f2b3b96d9fc7f<br>


### 5 Cisco IOS XRdによるネットワーク構築<br>
#### (1)　SRV6 L3-VPNの構成と確認<br>
##### ア)　物理構成図<br> 
<img width="1188" height="580" alt="image" src="https://github.com/user-attachments/assets/09795233-228a-4c67-bf03-db4394833cc3" />

##### ア)　論理構成図<br> 
<img width="1196" height="591" alt="image" src="https://github.com/user-attachments/assets/98af6cdd-b839-44cb-929c-3746f03bafae" />


##### ア）全体構成（今回のコントロールプレーンとデータプレーンについて）<br>
<img width="1277" height="670" alt="image" src="https://github.com/user-attachments/assets/c02d353f-0a62-4ee6-bced-c5216a1f62c9" />

##### イ) XRd×3台及びnettshoot×2台の起動<br>
###### 以下のymlファイルを使用してコンテナを起動<br>


##### ウ）IS-ISによるIPv6 Underlayネットワークスの構築<br>
<img width="1337" height="614" alt="image" src="https://github.com/user-attachments/assets/bda59fc9-9dc4-423e-801e-59fcece1a8c1" />

###### IS-ISの設定(例：R1）　同様にR2,R3にも投入<br>
<img width="1379" height="572" alt="image" src="https://github.com/user-attachments/assets/80147683-4b7c-4943-acf9-3d5db49225a4" />

###### おさらい　IS-ISにおけるいNETアドレスについて<br>
<img width="1398" height="640" alt="image" src="https://github.com/user-attachments/assets/316cbc54-e6c3-4c65-9f3c-c1af0e4f6cfa" />

###### IS-IS設定後の確認<br>
<img width="1389" height="447" alt="image" src="https://github.com/user-attachments/assets/8ab318da-4d80-4cff-94a9-cb382eeb4b12" />

<img width="1385" height="420" alt="image" src="https://github.com/user-attachments/assets/1db9d91c-a40c-47b1-8e35-db537565db71" />

<img width="1384" height="535" alt="image" src="https://github.com/user-attachments/assets/1c33dd33-b28f-4c74-b0d3-088c2d1a8c1b" />

<img width="1381" height="600" alt="image" src="https://github.com/user-attachments/assets/531ba880-d634-40ff-ad42-c093de6720c7" />

##### エ) BGPによるネットワーク構築<br>


##### オ) BGPVPNv4、VRFの追加及び確認<br>


##### カ）SRv6設定及びデータプレーン確認<br>
  






