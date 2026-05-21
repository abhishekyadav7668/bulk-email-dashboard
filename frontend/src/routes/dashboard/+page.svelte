<script>
	import "./dashboard.css";

	let showModal = false;

	let campaignName = "";
	let emailContent = "";

	function openModal() {
		showModal = true;
	}

	function closeModal() {
		showModal = false;
	}

	function sendCampaign() {

		if (!campaignName || !emailContent) {
			alert("Please fill all fields");
			return;
		}

		alert("Campaign Sent Successfully 🚀");

		campaignName = "";
		emailContent = "";

		showModal = false;
	}

	function logout() {
		window.location.href = "/login";
	}
</script>

<div class="dashboard">

	<!-- NAVBAR -->

	<nav class="navbar">

		<div>

			<h1>Bulk Email Dashboard 🚀</h1>

			<p>
				Manage and monitor campaigns easily
			</p>

		</div>

		<div class="nav-buttons">

			<button on:click={openModal}>
				New Campaign
			</button>

			<button on:click={logout}>
				Logout
			</button>

		</div>

	</nav>

	<!-- WELCOME -->

	<div class="welcome-card">

		<h2>Welcome Abhishek </h2>

		<p>
			Send bulk emails with modern dashboard UI and manage campaigns easily.
		</p>

	</div>

	<!-- CARDS -->

	<div class="cards">

		<div class="card">

			<h3>Total Emails</h3>

			<p>1200</p>

		</div>

		<div class="card">

			<h3>Sent</h3>

			<p>980</p>

		</div>

		<div class="card">

			<h3>Failed</h3>

			<p>220</p>

		</div>

	</div>

	<!-- RECENT ACTIVITY -->

	<div class="activity-card">

		<h3>Recent Activity</h3>

		<div class="activity-row">

			<span>Email Campaign #1</span>

			<span>Success</span>

		</div>

		<div class="activity-row">

			<span>Newsletter Sent</span>

			<span>Delivered</span>

		</div>

		<div class="activity-row">

			<span>Promotion Campaign</span>

			<span>Failed</span>

		</div>

	</div>

</div>

<!-- MODAL -->

{#if showModal}

	<div class="overlay">

		<div class="modal">

			<h2>Create Campaign 🚀</h2>

			<input
				type="text"
				placeholder="Campaign Name"
				bind:value={campaignName}
			/>

			<textarea
				placeholder="Write Email Content"
				bind:value={emailContent}
			></textarea>

			<div class="modal-buttons">

				<button on:click={sendCampaign}>
					Send
				</button>

				<button on:click={closeModal}>
					Close
				</button>

			</div>

		</div>

	</div>

{/if}