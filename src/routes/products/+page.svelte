<script lang="ts">
	import ProductFilters from '$lib/components/ProductFilters.svelte';
	import ProductCard from '$lib/components/ProductCard.svelte';
	import ProductPagination from '$lib/components/ProductPagination.svelte';

	const products = [
		{
			slug: 'pitless-modular-truck-scale',
			series: 'SERIES 800-XT',
			title: 'Pitless Modular Truck Scale',
			image: 'https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=400&q=80',
			badge: 'bestseller' as const,
			specs: [
				{ label: 'Max Capacity', value: '80,000 kg' },
				{ label: 'Graduation', value: '10 kg' },
				{ label: 'Material', value: 'Galvanized Steel' },
				{ label: 'Length', value: '18m - 24m' },
			],
		},
		{
			slug: 'stainless-washdown-floor-scale',
			series: 'TITAN PRO-V',
			title: 'Stainless Washdown Floor Scale',
			image: 'https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=400&q=80',
			badge: 'customizable' as const,
			specs: [
				{ label: 'Max Capacity', value: '5,000 kg' },
				{ label: 'Graduation', value: '0.5 kg' },
				{ label: 'Environment', value: 'IP69K Rated' },
				{ label: 'Platform', value: '1200x1200mm' },
			],
		},
		{
			slug: 'digital-compression-load-cells',
			series: 'DYNACELL Z-4',
			title: 'Digital Compression Load Cells',
			image: 'https://images.unsplash.com/photo-1581092160562-40aa08e78837?w=400&q=80',
			badge: 'atex' as const,
			specs: [
				{ label: 'Unit Capacity', value: '30t - 50t' },
				{ label: 'Combined Acc.', value: '0.02%' },
				{ label: 'Interface', value: 'RS-485 / CAN' },
				{ label: 'Warranty', value: '5 Years' },
			],
		},
		{
			slug: 'analytical-laboratory-balance',
			series: 'MICROFINE SERIES',
			title: 'Analytical Laboratory Balance',
			image: 'https://images.unsplash.com/photo-1532187863486-abf9dbad1b69?w=400&q=80',
			specs: [
				{ label: 'Max Capacity', value: '220 g' },
				{ label: 'Readability', value: '0.1 mg' },
				{ label: 'Calib.', value: 'Internal Auto' },
				{ label: 'Connectivity', value: 'USB-C / LAN' },
			],
		},
		{
			slug: 'programmable-weight-indicator',
			series: 'INDICONTROL G2',
			title: 'Programmable Weight Indicator',
			image: 'https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=400&q=80',
			specs: [
				{ label: 'Display', value: '7" Touchscreen' },
				{ label: 'Inputs', value: '8 Digital I/O' },
				{ label: 'Protocol', value: 'Modbus/TCP' },
				{ label: 'Enclosure', value: 'SS NEMA 4X' },
			],
		},
		{
			slug: 'digital-industrial-crane-scale',
			series: 'LIFTMAX SERIES',
			title: 'Digital Industrial Crane Scale',
			image: 'https://images.unsplash.com/photo-1581092160562-40aa08e78837?w=400&q=80',
			badge: 'low-stock' as const,
			specs: [
				{ label: 'Max Capacity', value: '15,000 kg' },
				{ label: 'Safety Factor', value: '500% UL' },
				{ label: 'Battery', value: '80h Operation' },
				{ label: 'Remote', value: 'Incl. Wireless' },
			],
		},
	];

	let capacity = $state({ under1t: false, '1t-20t': true, '20t-80t': true, over80t: false });
	let industry = $state({ mining: false, logistics: false, agriculture: false });
	let protection = $state({ ip67: false, ip68: false, washdown: true, atex: true });
	let activeTags = $state(['Truck Scales']);
	let sortBy = $state('accuracy-desc');
	let currentPage = $state(1);
	let filtersOpen = $state(false);

	function removeTag(tag: string) {
		activeTags = activeTags.filter((t) => t !== tag);
	}
	function clearAll() {
		activeTags = [];
		capacity = { under1t: false, '1t-20t': false, '20t-80t': false, over80t: false };
		industry = { mining: false, logistics: false, agriculture: false };
		protection = { ip67: false, ip68: false, washdown: false, atex: false };
	}
	function updateCapacity(key: string, checked: boolean) {
		capacity = { ...capacity, [key]: checked };
	}
	function updateIndustry(key: string, checked: boolean) {
		industry = { ...industry, [key]: checked };
	}
	function updateProtection(key: string, selected: boolean) {
		protection = { ...protection, [key]: selected };
	}
</script>

<svelte:head>
	<title>Industrial Heavy-Duty Scales | RAPIDSCALES</title>
</svelte:head>

<div class="min-h-screen bg-[#F7F8FA]">
	<div class="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
		<!-- Page header -->
		<div class="mb-6 flex flex-col gap-4 sm:mb-8 lg:flex-row lg:items-center lg:justify-between">
			<div>
				<h1
					class="text-2xl font-bold text-[#1A202C] sm:text-3xl lg:text-4xl"
					style="font-family: 'Montserrat', sans-serif"
				>
					Industrial Heavy-Duty Scales
				</h1>
				<p class="mt-1 text-sm text-[#6B7280] sm:text-base">
					Showing 24 high-precision weighing systems.
				</p>
			</div>
			<div class="flex items-center gap-2">
				<span class="text-sm font-semibold text-[#1A202C]">Sort by:</span>
				<select
					bind:value={sortBy}
					class="rounded-lg border border-[#E5E7EB] bg-white px-3 py-2 text-sm text-[#1A202C] focus:border-[#FF9900] focus:outline-none focus:ring-1 focus:ring-[#FF9900]"
				>
					<option value="accuracy-desc">Accuracy: Highest to Lowest</option>
					<option value="accuracy-asc">Accuracy: Lowest to Highest</option>
					<option value="capacity-desc">Capacity: Highest to Lowest</option>
					<option value="capacity-asc">Capacity: Lowest to Highest</option>
				</select>
			</div>
		</div>

		<!-- Main layout: sidebar + grid -->
		<div class="flex flex-col gap-8 lg:flex-row lg:gap-10">
			<!-- Filters sidebar -->
			<div class="lg:w-64 lg:shrink-0 xl:w-72">
				<button
					type="button"
					class="mb-4 flex w-full items-center justify-between rounded-lg border border-[#E5E7EB] bg-white px-4 py-3 text-left text-sm font-semibold text-[#1A202C] lg:hidden"
					onclick={() => (filtersOpen = !filtersOpen)}
				>
					Refine Search
					<svg class="h-5 w-5 transition-transform {filtersOpen ? 'rotate-180' : ''}" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
					</svg>
				</button>
				<div class="{filtersOpen ? 'block' : 'hidden'} lg:block">
					<ProductFilters
					{capacity}
					{industry}
					{protection}
					{activeTags}
					onCapacityChange={updateCapacity}
					onIndustryChange={updateIndustry}
					onProtectionChange={updateProtection}
					onRemoveTag={removeTag}
					onClearAll={clearAll}
				/>
				</div>
			</div>

			<!-- Product grid -->
			<div class="min-w-0 flex-1">
				<div class="grid gap-6 sm:grid-cols-2 xl:grid-cols-3">
					{#each products as product}
						<ProductCard
							slug={product.slug}
							series={product.series}
							title={product.title}
							specs={product.specs}
							image={product.image}
							badge={product.badge}
						/>
					{/each}
				</div>
				<ProductPagination
					currentPage={currentPage}
					totalPages={8}
					onPageChange={(p) => (currentPage = p)}
				/>
			</div>
		</div>
	</div>
</div>
