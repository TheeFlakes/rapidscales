<script lang="ts">
	import ExpertConsultation from './ExpertConsultation.svelte';

	interface Props {
		capacity: Record<string, boolean>;
		industry: Record<string, boolean>;
		protection: Record<string, boolean>;
		activeTags: string[];
		onCapacityChange?: (key: string, checked: boolean) => void;
		onIndustryChange?: (key: string, checked: boolean) => void;
		onProtectionChange?: (key: string, selected: boolean) => void;
		onRemoveTag?: (tag: string) => void;
		onClearAll?: () => void;
	}

	let {
		capacity = { under1t: false, '1t-20t': true, '20t-80t': true, over80t: false },
		industry = { mining: false, logistics: false, agriculture: false },
		protection = { ip67: false, ip68: false, washdown: true, atex: true },
		activeTags = ['Truck Scales'],
		onCapacityChange,
		onIndustryChange,
		onProtectionChange,
		onRemoveTag,
		onClearAll,
	}: Props = $props();

	let capacityOpen = $state(true);
	let industryOpen = $state(true);
	let protectionOpen = $state(true);
</script>

<aside class="w-full shrink-0 lg:w-64 xl:w-72">
	<div class="space-y-6">
		<!-- REFINE SEARCH header -->
		<h3 class="text-sm font-bold uppercase tracking-wide text-[#1A202C]">
			Refine Search
		</h3>

		<!-- Active filters -->
		{#if activeTags.length > 0}
			<div class="flex flex-wrap items-center gap-2">
				{#each activeTags as tag}
					<span
						class="inline-flex items-center gap-1.5 rounded-md bg-[#E5E7EB] px-2.5 py-1 text-xs font-medium text-[#1A202C]"
					>
						{tag}
						<button
							type="button"
							class="hover:text-[#FF9900] focus:outline-none"
							aria-label="Remove {tag}"
							onclick={() => onRemoveTag?.(tag)}
						>
							<svg class="h-3.5 w-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
							</svg>
						</button>
					</span>
				{/each}
				<button
					type="button"
					class="text-xs font-medium text-[#FF9900] hover:underline focus:outline-none"
					onclick={() => onClearAll?.()}
				>
					Clear All
				</button>
			</div>
		{/if}

		<!-- Capacity Range -->
		<div class="border-b border-[#E5E7EB] pb-4">
			<button
				type="button"
				class="flex w-full items-center justify-between py-2 text-left text-sm font-semibold text-[#1A202C] focus:outline-none"
				onclick={() => (capacityOpen = !capacityOpen)}
			>
				Capacity Range
				<svg
					class="h-4 w-4 transition-transform {capacityOpen ? 'rotate-180' : ''}"
					fill="none"
					stroke="currentColor"
					viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
				</svg>
			</button>
			{#if capacityOpen}
				<div class="mt-2 space-y-2">
					<label class="flex cursor-pointer items-center gap-2 text-sm text-[#4B5563]">
						<input
							type="checkbox"
							checked={capacity.under1t}
							onchange={(e) => onCapacityChange?.('under1t', e.currentTarget.checked)}
							class="h-4 w-4 rounded border-[#D1D5DB] text-[#FF9900] focus:ring-[#FF9900]"
						/>
						Under 1,000kg
					</label>
					<label class="flex cursor-pointer items-center gap-2 text-sm text-[#4B5563]">
						<input
							type="checkbox"
							checked={capacity['1t-20t']}
							onchange={(e) => onCapacityChange?.('1t-20t', e.currentTarget.checked)}
							class="h-4 w-4 rounded border-[#D1D5DB] text-[#FF9900] focus:ring-[#FF9900]"
						/>
						1t - 20t
					</label>
					<label class="flex cursor-pointer items-center gap-2 text-sm text-[#4B5563]">
						<input
							type="checkbox"
							checked={capacity['20t-80t']}
							onchange={(e) => onCapacityChange?.('20t-80t', e.currentTarget.checked)}
							class="h-4 w-4 rounded border-[#D1D5DB] text-[#FF9900] focus:ring-[#FF9900]"
						/>
						20t - 80t
					</label>
					<label class="flex cursor-pointer items-center gap-2 text-sm text-[#4B5563]">
						<input
							type="checkbox"
							checked={capacity.over80t}
							onchange={(e) => onCapacityChange?.('over80t', e.currentTarget.checked)}
							class="h-4 w-4 rounded border-[#D1D5DB] text-[#FF9900] focus:ring-[#FF9900]"
						/>
						Over 80t
					</label>
				</div>
			{/if}
		</div>

		<!-- Industry Application -->
		<div class="border-b border-[#E5E7EB] pb-4">
			<button
				type="button"
				class="flex w-full items-center justify-between py-2 text-left text-sm font-semibold text-[#1A202C] focus:outline-none"
				onclick={() => (industryOpen = !industryOpen)}
			>
				<span class="flex items-center gap-2">
					<svg class="h-4 w-4 text-[#6B7280]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
					</svg>
					Industry Application
				</span>
				<svg
					class="h-4 w-4 transition-transform {industryOpen ? 'rotate-180' : ''}"
					fill="none"
					stroke="currentColor"
					viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
				</svg>
			</button>
			{#if industryOpen}
				<div class="mt-2 space-y-2">
					<label class="flex cursor-pointer items-center gap-2 text-sm text-[#4B5563]">
						<input
							type="checkbox"
							checked={industry.mining}
							onchange={(e) => onIndustryChange?.('mining', e.currentTarget.checked)}
							class="h-4 w-4 rounded border-[#D1D5DB] text-[#FF9900] focus:ring-[#FF9900]"
						/>
						Mining & Quarry
					</label>
					<label class="flex cursor-pointer items-center gap-2 text-sm text-[#4B5563]">
						<input
							type="checkbox"
							checked={industry.logistics}
							onchange={(e) => onIndustryChange?.('logistics', e.currentTarget.checked)}
							class="h-4 w-4 rounded border-[#D1D5DB] text-[#FF9900] focus:ring-[#FF9900]"
						/>
						Logistics & Freight
					</label>
					<label class="flex cursor-pointer items-center gap-2 text-sm text-[#4B5563]">
						<input
							type="checkbox"
							checked={industry.agriculture}
							onchange={(e) => onIndustryChange?.('agriculture', e.currentTarget.checked)}
							class="h-4 w-4 rounded border-[#D1D5DB] text-[#FF9900] focus:ring-[#FF9900]"
						/>
						Agriculture
					</label>
				</div>
			{/if}
		</div>

		<!-- Protection Rating -->
		<div class="border-b border-[#E5E7EB] pb-4">
			<button
				type="button"
				class="flex w-full items-center justify-between py-2 text-left text-sm font-semibold text-[#1A202C] focus:outline-none"
				onclick={() => (protectionOpen = !protectionOpen)}
			>
				<span class="flex items-center gap-2">
					<svg class="h-4 w-4 text-[#6B7280]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
					</svg>
					Protection Rating
				</span>
				<svg
					class="h-4 w-4 transition-transform {protectionOpen ? 'rotate-180' : ''}"
					fill="none"
					stroke="currentColor"
					viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
				</svg>
			</button>
			{#if protectionOpen}
				<div class="mt-3 flex flex-wrap gap-2">
					<button
						type="button"
						class="rounded-lg px-3 py-1.5 text-xs font-medium transition-colors {protection.ip67
							? 'bg-[#FFE4CC] text-[#FF9900]'
							: 'bg-[#E5E7EB] text-[#6B7280] hover:bg-[#D1D5DB]'}"
						onclick={() => onProtectionChange?.('ip67', !protection.ip67)}
					>
						IP67
					</button>
					<button
						type="button"
						class="rounded-lg px-3 py-1.5 text-xs font-medium transition-colors {protection.ip68
							? 'bg-[#FFE4CC] text-[#FF9900]'
							: 'bg-[#E5E7EB] text-[#6B7280] hover:bg-[#D1D5DB]'}"
						onclick={() => onProtectionChange?.('ip68', !protection.ip68)}
					>
						IP68
					</button>
					<button
						type="button"
						class="rounded-lg px-3 py-1.5 text-xs font-medium transition-colors {protection.washdown
							? 'bg-[#FFE4CC] text-[#FF9900]'
							: 'bg-[#E5E7EB] text-[#6B7280] hover:bg-[#D1D5DB]'}"
						onclick={() => onProtectionChange?.('washdown', !protection.washdown)}
					>
						Washdown
					</button>
					<button
						type="button"
						class="rounded-lg px-3 py-1.5 text-xs font-medium transition-colors {protection.atex
							? 'bg-[#FFE4CC] text-[#FF9900]'
							: 'bg-[#E5E7EB] text-[#6B7280] hover:bg-[#D1D5DB]'}"
						onclick={() => onProtectionChange?.('atex', !protection.atex)}
					>
						ATEX
					</button>
				</div>
			{/if}
		</div>

		<ExpertConsultation />
	</div>
</aside>
