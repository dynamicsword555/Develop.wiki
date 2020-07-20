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
		<td>すべてのオブジェクトのAwakeの後に実行される</td>
	</tr>
	<tr>
		<td>Update</td>
		<td>オブジェクトがアクティブの場合フレーム毎に実行される</td>
	</tr>
	<tr>
		<td>LastUpdate</td>
		<td>すべてのオブジェクトのUpdateの後に実行される</td>
	</tr>
	<tr>
		<td>FixedUpdate</td>
		<td>秒数ではなく、固定された秒数毎に実行される。物理法則、一定間隔で変化させたい場合に便利。</td>
	</tr>
</table>

### フレーム毎に実行したい場合 
<table>
	<tr>
		<td>軽い作業</td>
		<td>Awakeに記述</td>
	</tr>
	<tr>
		<td>重たい処理</td>
		<td>コルーチンに記述</td>
	</tr>
</table>




　  　　　　　
### テスト