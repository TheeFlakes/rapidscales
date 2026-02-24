<script lang="ts">
	import { slide } from 'svelte/transition';
	import { onMount } from 'svelte';

	let mobileMenuOpen = $state(false);
	let productsOpen = $state(false);
	let servicesOpen = $state(false);

	function closeDropdowns() {
		productsOpen = false;
		servicesOpen = false;
	}

	onMount(() => {
		const handleKeydown = (e: KeyboardEvent) => {
			if (e.key === 'Escape') {
				mobileMenuOpen = false;
				closeDropdowns();
			}
		};
		window.addEventListener('keydown', handleKeydown);
		return () => window.removeEventListener('keydown', handleKeydown);
	});
</script>

<nav
	class="sticky top-0 z-50 flex items-center justify-between gap-4 bg-[#171D27] px-4 py-3 lg:px-6"
>
	<!-- Logo + Brand -->
	<a
		href="/"
		class="flex shrink-0 items-center gap-2 focus:outline-none"
	>
		<!-- Orange logo block with scale icon -->
		<div
			class="flex h-11 w-12 shrink-0 items-center justify-center rounded-r-lg bg-[#FF9900] transition-colors duration-200 hover:bg-[#e68a00]"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				viewBox="0 0 24 24"
				class="h-6 w-6 text-white"
				aria-hidden="true"
			>
				<!-- Scale/gauge: circular base + upward needle -->
				<circle cx="12" cy="12" r="9" fill="none" stroke="currentColor" stroke-width="2" />
				<path fill="currentColor" d="M12 8l-2 6h4l-2-6z" transform="rotate(-90 12 12)" />
			</svg>
		</div>
		<span
			class="text-lg font-bold uppercase tracking-tight text-white lg:text-xl"
			style="font-family: 'Montserrat', 'Roboto', sans-serif"
		>
			RAPIDSCALES
		</span>
	</a>

	<!-- Desktop nav links -->
	<div
		class="hidden items-center gap-6 lg:flex lg:gap-8"
		aria-label="Main navigation"
	>
		<!-- Products dropdown -->
		<div class="relative">
			<button
				type="button"
				class="flex items-center gap-1 text-sm font-medium text-white transition-colors duration-200 hover:text-[#FF9900] focus:outline-none"
				aria-expanded={productsOpen}
				aria-haspopup="true"
				aria-controls="products-menu"
				onclick={() => {
					servicesOpen = false;
					productsOpen = !productsOpen;
				}}
			>
				Products
				<svg
					class="h-4 w-4 transition-transform duration-200 {productsOpen ? 'rotate-180' : ''}"
					fill="none"
					stroke="currentColor"
					viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
				</svg>
			</button>
			{#if productsOpen}
				<div
					id="products-menu"
					class="absolute left-0 top-full z-10 mt-1 min-w-[180px] rounded-lg border border-[#2D343F] bg-[#171D27] py-2 shadow-lg"
					transition:slide={{ duration: 200 }}
					role="menu"
				>
					<a
						href="/products"
						class="block px-4 py-2 text-sm text-white transition-colors duration-200 hover:bg-[#2D343F] hover:text-[#FF9900]"
						role="menuitem"
						onclick={closeDropdowns}
					>
						All Products
					</a>
					<a
						href="/products"
						class="block px-4 py-2 text-sm text-white transition-colors duration-200 hover:bg-[#2D343F] hover:text-[#FF9900]"
						role="menuitem"
						onclick={closeDropdowns}
					>
						Scales
					</a>
					<a
						href="/products/equipment"
						class="block px-4 py-2 text-sm text-white transition-colors duration-200 hover:bg-[#2D343F] hover:text-[#FF9900]"
						role="menuitem"
						onclick={closeDropdowns}
					>
						Equipment
					</a>
					<a
						href="/products/accessories"
						class="block px-4 py-2 text-sm text-white transition-colors duration-200 hover:bg-[#2D343F] hover:text-[#FF9900]"
						role="menuitem"
						onclick={closeDropdowns}
					>
						Accessories
					</a>
				</div>
			{/if}
		</div>

		<!-- Services dropdown -->
		<div class="relative">
			<button
				type="button"
				class="flex items-center gap-1 text-sm font-medium text-white transition-colors duration-200 hover:text-[#FF9900] focus:outline-none"
				aria-expanded={servicesOpen}
				aria-haspopup="true"
				aria-controls="services-menu"
				onclick={() => {
					productsOpen = false;
					servicesOpen = !servicesOpen;
				}}
			>
				Services
				<svg
					class="h-4 w-4 transition-transform duration-200 {servicesOpen ? 'rotate-180' : ''}"
					fill="none"
					stroke="currentColor"
					viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
				</svg>
			</button>
			{#if servicesOpen}
				<div
					id="services-menu"
					class="absolute left-0 top-full z-10 mt-1 min-w-[180px] rounded-lg border border-[#2D343F] bg-[#171D27] py-2 shadow-lg"
					transition:slide={{ duration: 200 }}
					role="menu"
				>
					<a
						href="/services/calibration"
						class="block px-4 py-2 text-sm text-white transition-colors duration-200 hover:bg-[#2D343F] hover:text-[#FF9900]"
						role="menuitem"
						onclick={closeDropdowns}
					>
						Calibration
					</a>
					<a
						href="/services/repair"
						class="block px-4 py-2 text-sm text-white transition-colors duration-200 hover:bg-[#2D343F] hover:text-[#FF9900]"
						role="menuitem"
						onclick={closeDropdowns}
					>
						Repair
					</a>
					<a
						href="/services/support"
						class="block px-4 py-2 text-sm text-white transition-colors duration-200 hover:bg-[#2D343F] hover:text-[#FF9900]"
						role="menuitem"
						onclick={closeDropdowns}
					>
						Support
					</a>
				</div>
			{/if}
		</div>

		<a
			href="/industries"
			class="text-sm font-medium text-white transition-colors duration-200 hover:text-[#FF9900] focus:outline-none"
		>
			Industries
		</a>
		<a
			href="/compliance"
			class="text-sm font-medium text-white transition-colors duration-200 hover:text-[#FF9900] focus:outline-none"
		>
			Compliance
		</a>
	</div>

	<!-- CTA (desktop) -->
	<div class="hidden shrink-0 items-center lg:flex">
		<a
			href="/quote"
			class="flex h-11 items-center rounded-lg bg-[#FF9900] px-5 text-sm font-bold uppercase tracking-wide text-white transition-colors duration-200 hover:bg-[#e68a00] focus:outline-none"
		>
			Request a Quote
		</a>
	</div>

	<!-- Mobile: hamburger + CTA -->
	<div class="flex items-center gap-3 lg:hidden">
		<a
			href="/quote"
			class="rounded-lg bg-[#FF9900] px-4 py-2.5 text-xs font-bold uppercase tracking-wide text-white transition-colors duration-200 hover:bg-[#e68a00] focus:outline-none"
		>
			Request Quote
		</a>
		<button
			type="button"
			class="flex h-11 w-11 shrink-0 items-center justify-center rounded-lg text-white transition-colors duration-200 hover:bg-[#2D343F] focus:outline-none"
			aria-expanded={mobileMenuOpen}
			aria-controls="mobile-menu"
			aria-label="Toggle menu"
			onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
		>
			{#if mobileMenuOpen}
				<svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
				</svg>
			{:else}
				<svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
				</svg>
			{/if}
		</button>
	</div>
</nav>

<!-- Mobile menu overlay -->
{#if mobileMenuOpen}
	<div
		class="fixed inset-0 z-40 bg-black/50 lg:hidden"
		aria-hidden="true"
		onclick={() => (mobileMenuOpen = false)}
	></div>
{/if}

<!-- Mobile menu panel -->
{#if mobileMenuOpen}
	<div
		id="mobile-menu"
		class="fixed left-0 right-0 top-[68px] z-40 max-h-[calc(100vh-68px)] overflow-y-auto bg-[#171D27] shadow-xl lg:hidden"
		transition:slide={{ duration: 250 }}
	>
		<div class="flex flex-col gap-0 border-t border-[#2D343F] px-4 py-4">
			<a
				href="/products"
				class="border-b border-[#2D343F] py-4 text-base font-medium text-white transition-colors duration-200 active:text-[#FF9900]"
				onclick={() => (mobileMenuOpen = false)}
			>
				Products
			</a>
			<a
				href="/services"
				class="border-b border-[#2D343F] py-4 text-base font-medium text-white transition-colors duration-200 active:text-[#FF9900]"
				onclick={() => (mobileMenuOpen = false)}
			>
				Services
			</a>
			<a
				href="/industries"
				class="border-b border-[#2D343F] py-4 text-base font-medium text-white transition-colors duration-200 active:text-[#FF9900]"
				onclick={() => (mobileMenuOpen = false)}
			>
				Industries
			</a>
			<a
				href="/compliance"
				class="border-b border-[#2D343F] py-4 text-base font-medium text-white transition-colors duration-200 active:text-[#FF9900]"
				onclick={() => (mobileMenuOpen = false)}
			>
				Compliance
			</a>

			<a
				href="/quote"
				class="mt-4 flex h-12 items-center justify-center rounded-lg bg-[#FF9900] text-sm font-bold uppercase tracking-wide text-white transition-colors duration-200 active:bg-[#e68a00] focus:outline-none"
				onclick={() => (mobileMenuOpen = false)}
			>
				Request a Quote
			</a>
		</div>
	</div>
{/if}
