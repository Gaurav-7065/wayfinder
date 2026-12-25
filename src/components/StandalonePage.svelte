<script lang="ts">
	import type { Snippet } from 'svelte';

	interface Props {
		children?: Snippet;
	}

	let { children }: Props = $props();
</script>

<div class="h-full overflow-y-auto">
	<div class="mx-auto max-w-5xl p-4">
		{@render children?.()}
	</div>
</div>
