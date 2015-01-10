## Rubyのインストール
* RVMをインストール　
  * sudo apt-get install curl
  * sudo apt-get install git  
  * 適当にググって入れる。色々エラーメッセージ見たいのが出るが、言われたとおりやればインストールできるはず
  * source ~/.bash_profile
* Rubyインストール
　* rvm list knownでインストール可能なバージョンを調べる
　* rvm install 1.9.3とか
* Gemの管理
  * global意外のgemsetを持ちたいとき(railsの時とか)。rubyとrailsのバージョンを組み合わせたい
  * ruby1.9.3でrails3.2系と4.0系を使いたい
    * gemsetを作る  
      `rvm gemset create rails32  # rails3.2用のgemsetを作る  
       rvm gemset create rails40  #rails4.0用のgemsetを作る  
       rvm 1.9.3@rails32 # `  
    * gemsetの使い分け
  `
  `
