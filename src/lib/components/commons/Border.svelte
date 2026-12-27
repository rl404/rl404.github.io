<script lang="ts">
	import type { ClassValue } from 'svelte/elements';

	interface Props {
		class?: ClassValue;
	}

	let { class: className }: Props = $props();
</script>

<div class="{className} inline-flex w-full items-center justify-center">
	<hr />
</div>
