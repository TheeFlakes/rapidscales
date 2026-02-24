<script lang="ts">
	interface Spec {
		label: string;
		value: string;
	}

	interface Props {
		slug: string;
		series: string;
		title: string;
		specs: Spec[];
		image: string;
		badge?: 'in-stock' | 'bestseller' | 'customizable' | 'atex' | 'low-stock';
	}

	let { slug, series, title, specs, image, badge }: Props = $props();

	const badgeStyles: Record<string, string> = {
		'in-stock': 'bg-green-500/90 text-white',
		bestseller: 'bg-[#FF9900] text-white',
		customizable: 'bg-blue-200 text-blue-900',
		atex: 'bg-[#FF9900] text-white',
		'low-stock': 'bg-red-500/90 text-white',
	};

	const badgeLabels: Record<string, string> = {
		'in-stock': 'IN STOCK',
		bestseller: 'BESTSELLER',
		customizable: 'CUSTOMIZABLE',
		atex: 'ATEX CERTIFIED',
		'low-stock': 'LOW STOCK',
	};
</script>

<article
	class="flex flex-col overflow-hidden rounded-xl border border-[#E5E7EB] bg-white shadow-sm transition-shadow hover:shadow-md"
>
	<div class="relative aspect-[4/3] overflow-hidden bg-[#F3F4F6]">
		<img
			src={image}
			alt={title}
			class="h-full w-full object-contain p-4"
			loading="lazy"
		/>
		{#if badge}
			<div
				class="absolute left-3 top-3 rounded px-2 py-1 text-xs font-bold uppercase tracking-wide {badgeStyles[badge] ?? 'bg-gray-200 text-gray-800'}"
			>
				{badgeLabels[badge] ?? badge}
			</div>
		{/if}
	</div>
	<div class="flex flex-1 flex-col p-4 sm:p-5">
		<p class="text-xs font-semibold uppercase tracking-wide text-[#FF9900]">{series}</p>
		<h3 class="mt-1 text-base font-bold text-[#1A202C] sm:text-lg">{title}</h3>
		<div class="mt-3 grid grid-cols-2 gap-x-4 gap-y-1.5 text-sm">
			{#each specs as spec}
				<div class="flex flex-col">
					<span class="text-[#6B7280]">{spec.label}:</span>
					<span class="font-medium text-[#1A202C]">{spec.value}</span>
				</div>
			{/each}
		</div>
		<div class="mt-4 flex items-center gap-3">
			<a
				href="/products/{slug}"
				class="inline-flex flex-1 items-center justify-center gap-2 rounded-lg bg-[#FF9900] px-4 py-2.5 text-sm font-bold uppercase tracking-wide text-white transition-colors hover:bg-[#e68a00] focus:outline-none"
			>
				View Specs
				<svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
				</svg>
			</a>
			<button
				type="button"
				class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg border border-[#E5E7EB] text-[#6B7280] transition-colors hover:border-[#FF9900] hover:text-[#FF9900] focus:outline-none"
				aria-label="Compare"
			>
				<svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4" />
				</svg>
			</button>
		</div>
	</div>
</article>
