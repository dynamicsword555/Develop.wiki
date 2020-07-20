# 技術メモ_Unity
## 基本メソッド
<table>
	<tr>
		<td>OnEnable</td>
		<td>オブジェクトが有効な状態になるたび実行される</td>
	</tr>
	<tr>
		<td>Awake</td>
		<td>シーン内でオブジェクトが生成された直後に実行される(初回のみ)</br></td>
	</tr>
	<tr>
		<td>Start</td>
		<td>全オブジェクトのAwakeの後に実行される</td>
	</tr>
	<tr>
		<td>Update</td>
		<td>オブジェクトがアクティブの場合フレーム毎に実行される</td>
	</tr>
	<tr>
		<td>LastUpdate</td>
		<td>全オブジェクトのUpdateの後に実行される</td>
	</tr>
	<tr>
		<td>FixedUpdate</td>
		<td>固定された秒数毎に実行される</td>
	</tr>
</table>


### フレーム毎に実行したい場合 
<table>
	<tr>
		<td>軽い作業</td>
		<td>Awakeに記述。</td>
	</tr>
	<tr>
		<td>重たい処理</td>
		<td>コルーチンに記述。モノの移動などはこっち。</td>
	</tr>
</table>

***
IEnumerator MoveKinoko(){<br>
　　 while(true){<br>
　　　　 //1フレームX座標1分移動する<br>
　　　　 transform.Translate(1,0,0);<br>

　　　　 //一旦制御を返して、他の処理を続けてもらう<br>
　　　　 //次フレームまで待機<br>
　　　　 yeield return null;　　

　　　　 //もしくは60s待機<br>
　　　　 yeield return new WaitForSeconds(60);<br>

　　　　 //もしくはコルーチンを終了<br>
　　　　 yeield break;<br>
　　 }<br>
}<br>

public class Kinoko : MonoBehaviour<br>
{<br>
　　 void Start()<br>
　　 {<br>
　　 　　 //マリオINでフラグがONになりキノコが出現。横に走り去っていく、みたいな感じ？<br>
　　 　　 StartCoroutine("MoveKinoko");<br>
　　 }<br>
...<br>
}<br>

***

