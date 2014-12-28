# Railsメモ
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
`resources :members do 
`


## Session関連
