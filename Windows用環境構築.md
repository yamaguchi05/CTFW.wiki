# git clone
https://github.com/yamaguchi05/CTFW.git~

# cd CTFW
※常駐者の場合はVagrantfileの中身を変える必要があります。
「N_MARUYAMA-PC」を「PC64027-7010」に変更してください。
うまいことできないか模索中です。

# vagrant up

# vagrant ssh

# poderosa で指定されたものにログイン
ID：vagrant
PASS：vagrant

# sudo chef-solo -c /vagrant/solo.rb -j /vagrant/nodes/ctfw.json

# レシピにそってインストール！！



