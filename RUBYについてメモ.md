## RubyとRailsのインストール
* RVMをインストール　
  * sudo apt-get install curl
  * sudo apt-get install git  
  * apt-get -y install patch gawk g++ gcc make libc6-dev libreadline6-dev zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 autoconf libgdbm-dev libncurses5-dev automake libtool bison pkg-config libffi-dev
   35  sudo apt-get -y install patch gawk g++ gcc make libc6-dev libreadline6-dev zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 autoconf libgdbm-dev libncurses5-dev automake libtool bison pkg-config libffi-dev
  
  * 適当にググって入れる。色々エラーメッセージ見たいのが出るが、言われたとおりやればインストールできるはず
  * bashrcに下記を書いて、sourceする  
    if [[ -s $HOME/.rvm/scripts/rvm ]]; then  
    source $HOME/.rvm/scripts/rvm  
    fi  
* Rubyインストール
　* rvm list knownでインストール可能なバージョンを調べる
　* rvm install 1.9.3とか
* Gemの管理
  * global意外のgemsetを持ちたいとき(railsの時とか)。rubyとrailsのバージョンを組み合わせたい
  * ruby1.9.3でrails3.2系と4.0系を使いたい。rubyのバージョンは1つだが、複数のgemを併用させたい
    * gemsetを作る  
    rvm gemset create rails32  # rails3.2用のgemsetを作る  
    rvm gemset create rails40  # rails4.0用のgemsetを作る   
    * gemsetの使い分け  
    rvm 1.9.3@rails32  # rails3.2というgemsetを使用    
    rvm 1.9.3@rails40  # rails4.0というgemsetを使用   
  * Gem切り替え  
| gemset | 操作 |   
|:-------:|:------:|   
|  rvm | hogehoge |   
| Left align | Right align | Center align |
|:-----------|------------:|:------------:|
| This       |        This |     This     |
| column     |      column |    column    |
| will       |        will |     will     |
| be         |          be |      be      |
| left       |       right |    center    |
| aligned    |     aligned |   aligned    |

* Railsインストール   
    gem install rails --version "=3.0.10"    #rails3.0.10を指定  
    gem install rails --version "~>3.0.0"    #rails3.0.x系の最新バージョンを指定  
