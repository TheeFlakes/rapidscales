<script lang="ts">
	import { page } from '$app/stores';

	const slug = $derived($page.params.slug ?? '');

	const productsMap: Record<string, { series: string; title: string; description: string; image: string; specs: { label: string; value: string }[] }> = {
		'pitless-modular-truck-scale': {
			series: 'SERIES 800-XT',
			title: 'Pitless Modular Truck Scale',
			description: 'Heavy-duty pitless modular truck scale designed for high-traffic weigh stations and industrial yards.',
			image: 'https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=800&q=80',
			specs: [
				{ label: 'Max Capacity', value: '80,000 kg' },
				{ label: 'Graduation', value: '10 kg' },
				{ label: 'Material', value: 'Galvanized Steel' },
				{ label: 'Length', value: '18m - 24m' },
			],
		},
		'stainless-washdown-floor-scale': {
			series: 'TITAN PRO-V',
			title: 'Stainless Washdown Floor Scale',
			description: 'IP69K-rated stainless steel floor scale for harsh washdown environments.',
			image: 'https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=800&q=80',
			specs: [
				{ label: 'Max Capacity', value: '5,000 kg' },
				{ label: 'Graduation', value: '0.5 kg' },
				{ label: 'Environment', value: 'IP69K Rated' },
				{ label: 'Platform', value: '1200x1200mm' },
			],
		},
	};

	const product = $derived(
		productsMap[slug] ?? {
			series: 'SERIES',
			title: slug ? slug.replace(/-/g, ' ') : 'Product',
			description: 'Industrial weighing solution.',
			image: 'https://images.unsplash.com/photo-1581092160562-40aa08e78837?w=800&q=80',
			specs: [],
		}
	);
</script>

<svelte:head>
	<title>{product.title} | RAPIDSCALES</title>
</svelte:head>

<div class="min-h-screen bg-[#F7F8FA]">
	<div class="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
		<a
			href="/products"
			class="mb-6 inline-flex items-center gap-2 text-sm font-medium text-[#FF9900] hover:underline"
		>
			<svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
			</svg>
			Back to Products
		</a>
		<div class="flex flex-col gap-8 lg:flex-row lg:gap-12">
			<div class="lg:w-1/2">
				<img
					src={product.image}
					alt={product.title}
					class="rounded-xl border border-[#E5E7EB] bg-white object-contain p-8 shadow-sm"
				/>
			</div>
			<div class="lg:w-1/2">
				<p class="text-sm font-semibold uppercase tracking-wide text-[#FF9900]">{product.series}</p>
				<h1
					class="mt-2 text-2xl font-bold text-[#1A202C] sm:text-3xl"
					style="font-family: 'Montserrat', sans-serif"
				>
					{product.title}
				</h1>
				<p class="mt-4 text-[#6B7280]">{product.description}</p>
				{#if product.specs.length > 0}
					<div class="mt-6 rounded-xl border border-[#E5E7EB] bg-white p-6">
						<h3 class="text-sm font-bold uppercase text-[#1A202C]">Specifications</h3>
						<dl class="mt-4 grid gap-3 sm:grid-cols-2">
							{#each product.specs as spec}
								<div>
									<dt class="text-sm text-[#6B7280]">{spec.label}</dt>
									<dd class="font-semibold text-[#1A202C]">{spec.value}</dd>
								</div>
							{/each}
						</dl>
					</div>
				{/if}
				<a
					href="/quote"
					class="mt-6 inline-flex items-center gap-2 rounded-lg bg-[#FF9900] px-6 py-3 text-sm font-bold uppercase tracking-wide text-white transition-colors hover:bg-[#e68a00]"
				>
					Request a Quote
					<svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
					</svg>
				</a>
			</div>
		</div>
	</div>
</div>
