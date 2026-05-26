<script lang="ts">
	import Infot from '$lib/Puhinfot.svelte';

	let { puhelin } = $props();

	let showInfo = $state(false);

	function hidePuhelin() {
		showInfo = false;
	}
</script>

<article>
	<div class="puhelin">
		<h2>{puhelin.name}</h2>
		<p>{puhelin.desc}</p>
		<div class="price">Hinta {puhelin.price} €</div>
		<button onclick={() => (showInfo = true)}>Lisätiedot</button>
	</div>
</article>

{#if showInfo}
	<Infot name={puhelin.name} details={puhelin.details} pic={puhelin.pic ?? null} {hidePuhelin} />
{/if}

<style>
	article {
		border: 1px solid black;
		box-shadow: 0 3px 8px rgba(0, 0, 0, 0.35);
		width: 80vw;
		margin: 2em auto 2em auto;
	}

	h2 {
		color: var(--main-color);
		text-shadow: 2px 2px 1px rgba(200, 200, 200, 0.38);
		border-bottom: 1px dotted black;
		padding: 1em;
		margin-top: 0;
		background-color: #eeeeff;
		font-size: 2em;
	}

	p {
		padding: 1em;
		font-size: 1.5em;
		font-style: italic;
	}

	.price {
		font-size: 2em;
		padding-inline: 1em;
		color: #7c3aed;
	}
	button {
		border: none;
		background: linear-gradient(135deg, #7c3aed, #ec4899);
		border-radius: 999px;
		padding: 0.75rem 1.25rem;
		margin: 2rem 2rem;
		font-size: 1rem;
		font-weight: 700;
		cursor: pointer;
		color: white;
		letter-spacing: 0.2px;
		box-shadow: 0 6px 14px rgba(0, 0, 0, 0.18);
		transition:
			transform 0.15s ease,
			box-shadow 0.15s ease,
			filter 0.15s ease;
	}

	button:hover {
		transform: translateY(-2px);
		box-shadow: 0 9px 20px rgba(0, 0, 0, 0.24);
		filter: brightness(1.05);
	}

	button:active {
		transform: translateY(0);
		box-shadow: 0 4px 10px rgba(0, 0, 0, 0.18);
	}
</style>
