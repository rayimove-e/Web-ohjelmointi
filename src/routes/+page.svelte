<script lang="ts">
	import Puhelimet from '$lib/Puhelimet.svelte';
	import { onMount } from 'svelte';

	type Puhelimet = {
		id: number;
		name: string;
		desc: string;
		price: number;
		details?: string;
		pic?: string;
	};

	let kaikkipuhelimet: Puhelimet[] = $state([]);

	onMount(async () => {
		const response = await fetch('/json/puhelimet.json');

		if (!response.ok) {
			throw new Error('Cannot fetch the data');
		}

		kaikkipuhelimet = await response.json();
	});
</script>

<div class="puhelimet">
	{#each kaikkipuhelimet as puhelin (puhelin.id)}
		<Puhelimet {puhelin} />
	{/each}
</div>
