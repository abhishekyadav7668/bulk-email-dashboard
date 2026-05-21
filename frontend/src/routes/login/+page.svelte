<script>

	let email = "";
	let password = "";

	function login() {

		const savedUser = JSON.parse(localStorage.getItem("user"));

		if (
			savedUser &&
			savedUser.email === email &&
			savedUser.password === password
		) {

			alert("Login Successful ✅");

			window.location.href = "/dashboard";

		} else {

			alert("Invalid Email or Password ❌");

		}
	}
</script>

<div class="login-page">

	<div class="login-box">

		<h1>Login</h1>

		<input bind:value={email} type="email" placeholder="Enter Email" />

		<input bind:value={password} type="password" placeholder="Enter Password" />

		<button on:click={login}>
			Login
		</button>

	</div>

</div>

<style>

.login-page{
	min-height:100vh;
	display:flex;
	justify-content:center;
	align-items:center;
	background:linear-gradient(to bottom,#000,#111827,#000);
}

.login-box{
	width:350px;
	padding:35px;
	border-radius:20px;
	background:rgba(255,255,255,0.05);
	backdrop-filter:blur(12px);
	display:flex;
	flex-direction:column;
	gap:18px;
	box-shadow:0 0 25px rgba(34,211,238,0.2);
}

h1{
	text-align:center;
	color:#22d3ee;
	font-size:35px;
}

input{
	padding:14px;
	border:none;
	border-radius:12px;
	background:#1f2937;
	color:white;
	font-size:16px;
	outline:none;
}

button{
	padding:14px;
	border:none;
	border-radius:12px;
	background:#22d3ee;
	color:white;
	font-size:16px;
	font-weight:bold;
	cursor:pointer;
	transition:0.3s;
}

button:hover{
	transform:scale(1.03);
	background:#06b6d4;
}

</style>