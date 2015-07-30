# コマンドプロンプトを開きます。

# git clone
適当なフォルダを作成しリポジトリ取得  
https://github.com/yamaguchi05/CTFW.git

# cd CTFW
※最初は仮想マシンのひな型をDLするので時間がかかります。  
以降新しいマシンを建ててもひな型として登録されているのですぐに構築できます。  
※常駐者、AW社内の方は「chef/centos-7.0」を以下の文字列に書き換えると、chef入りのVMが落とせます。  
常駐者：//PC64027-7010/share/package.box  
AW社内：//N_MARUYAMA-PC/share/package.box  

# vagrant up
vmを起動します

# vagrant ssh-config
vmに接続するための情報を表示

# VMにログインする
windowsでsshが使える環境ならvagrant sshのコマンドでログインできます。（cygwin等  
ターミナルソフトでログインする方は以下  
`host：192.168.33.10`  
`port：ssh-configで出力されたportを入力`  
`user：vagrant`  
`pass：vagrant`  

# chefをインストール
`sudo rpm -ivh https://opscode-omnibus-packages.s3.amazonaws.com/el/7/x86_64/chefdk-0.6.2-1.el7.x86_64.rpm`  
少し時間がかかります。

# chefで環境を構築
`sudo chef-solo -c /vagrant/solo.rb -j /vagrant/nodes/ctfw.json`  
レシピの中で未構築のものだけインストールされます。


