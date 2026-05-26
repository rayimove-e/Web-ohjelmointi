<script lang="ts">
	import Modal from '$lib/Puhmodal.svelte';

	interface PuhPropsit {
		name: string;
		details: string;
		pic: string | null;
		hidePuhelin: () => void;
	}

	let { name, details, pic, hidePuhelin }: PuhPropsit = $props();
</script>

<Modal>
	<h2>{name}</h2>

	<div class="moreinfo">
		<div class="details">{details}</div>

		<div class="image">
			{#if pic}
				<img src={pic} alt={name} />
			{:else}
				<div class="placeholderimg">👁️‍🗨️</div>
			{/if}
		</div>
	</div>

	<button onclick={hidePuhelin}>Sulje</button>
</Modal>

<style>
	h2 {
		padding: 0.5em 1em;
		font-size: 3rem;
		font-weight: bold;
		color: #7c3aed;
	}
	.moreinfo {
		display: flex;
		flex-direction: row;
	}

	.details {
		width: 50%;
		text-wrap-style: pretty;
		font-size: 2rem;
		font-style: oblique;
		margin-left: 2em;
		padding: 1em;
	}

	.image {
		width: 70%;
		display: flex;
		justify-content: center;
	}

	img {
		max-width: 70%;
		height: auto;
		border-radius: 30px;
	}

	.placeholderimg {
		font-size: 8em;
	}
	button {
		border: none;
		background: linear-gradient(135deg, #7c3aed, #1558e7);
		border-radius: 999px;
		padding: 0.75rem 1.25rem;
		margin: 2rem 2rem;
		font-size: 1rem;
		font-weight: 700;
		cursor: pointer;
		color: white;
		letter-spacing: 0.2px;
		box-shadow: 0 6px 14px rgba(0, 0, 0, 0.18);
	}
	button:hover {
		background: black;
		box-shadow: 0 9px 20px rgba(0, 0, 0, 0.24);
		filter: brightness(1.05);
	}
</style>
