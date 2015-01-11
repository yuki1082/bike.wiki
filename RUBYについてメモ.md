## RubyとRailsのインストール
* RVMをインストール　
  * sudo apt-get install curl
  * sudo apt-get install git  
  * apt-get -y install patch gawk g++ gcc make libc6-dev libreadline6-dev zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 autoconf libgdbm-dev libncurses5-dev automake libtool bison pkg-config libffi-dev
   35  sudo apt-get -y install patch gawk g++ gcc make libc6-dev libreadline6-dev zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 autoconf libgdbm-dev libncurses5-dev automake libtool bison pkg-config libffi-dev
  
  * 適当にググって入れる。色々エラーメッセージ見たいのが出るが、言われたとおりやればインストールできるはず
  * bashrcに下記を書いて、sourceする  
    ```shell
    if [[ -s $HOME/.rvm/scripts/rvm ]]; then  
    source $HOME/.rvm/scripts/rvm  
    fi  
    ```
* Rubyインストール
　* rvm list knownでインストール可能なバージョンを調べる
　* rvm install 1.9.3とか
* Gemの管理
  * global意外のgemsetを持ちたいとき(railsの時とか)。rubyとrailsのバージョンを組み合わせたい
  * ruby1.9.3でrails3.2系と4.0系を使いたい。rubyのバージョンは1つだが、複数のgemを併用させたい
    * gemsetを作る  
    ```ruby
    rvm gemset create rails32  # rails3.2用のgemsetを作る  
    rvm gemset create rails40  # rails4.0用のgemsetを作る   
    ```
    * gemsetの使い分け  
    rvm 1.9.3@rails32  # rails3.2というgemsetを使用    
    rvm 1.9.3@rails40  # rails4.0というgemsetを使用   
  * Gem切り替え  

  |RVMコマンド|操作  |  
  |:-----------:|:-----:|  
  |rvm use _version_ | _version_をつかう|
  |rvm --default _version_ | _version_ をdefaultに設定|
  |rvm gemset list | gemsetリストを取得|
  |rvm gemset create _gemset_ | _gemset_を作る|
  |rvm gemset use _gemset_ | _gemset_を利用する|
  |rvm _version_ @ _gemset_ | _version_の_gemset_を使用する|
  |rvm gemset use global | globalにもどす |
  
   

* Railsインストール   
    gem install rails --version "=3.0.10"    #rails3.0.10を指定  
    gem install rails --version "~>3.0.0"    #rails3.0.x系の最新バージョンを指定  
