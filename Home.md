# Railsメモ
## 環境セットアップ
* Ubuntu 12.04 LTSインストール(日本語の設定とか色々な異はことは下記参照)
  * http://walts.xii.jp/psp/blog/archives/436
  * http://www.mazn.net/blog/2014/07/06/1356.html
* RVM、RUBY、RAILSインストール
* SublimeText2　インストール

## Rails参考
* http://usagee.co.jp/
* http://railsdoc.com/active_support
* http://techracho.bpsinc.jp/hachi8833/2014_08_10/18726
* http://www.atmarkit.co.jp/ait/subtop/coding/rails/
* http://ruby.studio-kingdom.com/rails/guides/association_basics
* http://qiita.com/gaaamii/items/27d27fb7685b39744416 →画像uploadについて
* http://s3pw.com/qrefy/ ->jquery参考
* http://s3pw.com/milestoner/2014/05/how-to-create-photoll/#h2_7
* http://qiita.com/kidachi_/items/ebdb4b29336955903029
* http://qiita.com/itkrt2y/items/73d2df2c1b4c366604e6
## Routing(モデル名をmemberとした場合)
<table>
    <tr>
        <td>アクション</td>
        <td>パスを返すメソッド</td>
        <td>戻り値の例</td>
    </tr>
    <tr>
        <td>index</td>
        <td>members_path</td>
        <td>/members</td>
    </tr>
    <tr>
        <td>show</td>
        <td>member_path(member)</td>
        <td>/members/123</td>
    </tr>    
　　　<tr>
        <td>new</td>
        <td>new_member_path</td>
        <td>/members/new</td>
    </tr>
　　　<tr>
        <td>edit</td>
        <td>edit_member_path(member)</td>
        <td>/members/123/edit</td>
    </tr>
　　　<tr>
        <td>create</td>
        <td>members_path</td>
        <td>/members</td>
    </tr>
　　　<tr>
        <td>update</td>
        <td>member_path(member)</td>
        <td>members/123</td>
    </tr>
　　　<tr>
        <td>destroy</td>
        <td>member_path(member)</td>
        <td>members/123</td>
    </tr>

</table>
## Resourceのネスト
> Resourceのネスト方法  

```ruby
resources :members do  
  resouces :entries  
 end  
```
<table>
    <tr>
        <td>アクション</td>
        <td>パスを返すメソッド</td>
        <td>戻り値の例</td>
    </tr>
    <tr>
        <td>index</td>
        <td>members_path</td>
        <td>/members</td>
    </tr>
    <tr>
        <td>show</td>
        <td>member_path(member)</td>
        <td>/members/123</td>
    </tr>    
　　　<tr>
        <td>new</td>
        <td>new_member_path</td>
        <td>/members/new</td>
    </tr>
　　　<tr>
        <td>edit</td>
        <td>edit_member_path(member)</td>
        <td>/members/123/edit</td>
    </tr>
　　　<tr>
        <td>create</td>
        <td>members_path</td>
        <td>/members</td>
    </tr>
　　　<tr>
        <td>update</td>
        <td>member_path(member)</td>
        <td>members/123</td>
    </tr>
　　　<tr>
        <td>destroy</td>
        <td>member_path(member)</td>
        <td>members/123</td>
    </tr>
</table>
<br>

>  単数リソース

自分のアカウント情報を扱う場合。アプリケーションの中で自分のアカウント情報は1つしかないはず<br>
この様な情報は単数リソースとして扱う。　
```ruby
resource :account
```
| アクション      | パス           | パスを返すメソッド  |
| ------------- |----------------|------------------|
| show          | /account       | account_path     |
| new           | /account/new   | new_account_path |
| edit          | /account/new   | edit_account_path |
| create        | /account/      | account_path     |
| update        | /account/      | account_path     |
| destroy       | /account/      | account_path     |

## Session関連