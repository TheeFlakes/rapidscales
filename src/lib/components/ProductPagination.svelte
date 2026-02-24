<script lang="ts">
	interface Props {
		currentPage?: number;
		totalPages?: number;
		onPageChange?: (page: number) => void;
	}

	let { currentPage = 1, totalPages = 8, onPageChange }: Props = $props();

	const pages = $derived(
		totalPages <= 7
			? Array.from({ length: totalPages }, (_, i) => i + 1)
			: ([1, 2, 3, 'ellipsis', totalPages] as (number | 'ellipsis')[])
	);
</script>

<nav class="flex items-center justify-center gap-2 py-8" aria-label="Pagination">
	<button
		type="button"
		class="flex h-10 w-10 items-center justify-center rounded-lg border border-[#E5E7EB] text-[#6B7280] transition-colors hover:border-[#FF9900] hover:text-[#FF9900] disabled:opacity-50 focus:outline-none"
		disabled={currentPage <= 1}
		aria-label="Previous page"
		onclick={() => onPageChange?.(currentPage - 1)}
	>
		<svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
			<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
		</svg>
	</button>
	<div class="flex items-center gap-1">
		{#each pages as page}
			{#if page === 'ellipsis'}
				<span class="px-2 text-[#6B7280]">...</span>
			{:else}
				<button
					type="button"
					class="flex h-10 w-10 items-center justify-center rounded-lg text-sm font-semibold transition-colors focus:outline-none {currentPage === page
						? 'bg-[#FF9900] text-white'
						: 'text-[#1A202C] hover:bg-[#F3F4F6]'}"
					onclick={() => onPageChange?.(page)}
				>
					{page}
				</button>
			{/if}
		{/each}
	</div>
	<button
		type="button"
		class="flex h-10 w-10 items-center justify-center rounded-lg border border-[#E5E7EB] text-[#6B7280] transition-colors hover:border-[#FF9900] hover:text-[#FF9900] disabled:opacity-50 focus:outline-none"
		disabled={currentPage >= totalPages}
		aria-label="Next page"
		onclick={() => onPageChange?.(currentPage + 1)}
	>
		<svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
			<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
		</svg>
	</button>
</nav>
