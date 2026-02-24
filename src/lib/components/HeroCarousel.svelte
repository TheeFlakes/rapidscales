<script lang="ts">
	import { onMount } from 'svelte';
	import { fly } from 'svelte/transition';

	const slides = [
		{
			image: '/1.jpg',
			headline: 'PRECISION WEIGHING FOR',
			headlineAccent: 'INDUSTRIAL DEMANDS',
			description:
				'Accurate weighbridges and automation built for logistics and manufacturing.',
		},
		{
			image: '/2.jpg',
			headline: 'HEAVY-DUTY SOLUTIONS FOR',
			headlineAccent: 'LOGISTICS & TRANSPORT',
			description:
				'Robust vehicle scales and weighbridges built for construction sites, quarries, and high-traffic industrial yards.',
		},
		{
			image: '/3.jpg',
			headline: 'INTEGRATED SYSTEMS FOR',
			headlineAccent: 'MODERN OPERATIONS',
			description:
				'End-to-end weighing and automation solutions that connect your fleet, yard, and enterprise systems.',
		},
	];

	let activeIndex = $state(0);
	let autoplayInterval: ReturnType<typeof setInterval> | null = null;

	function goTo(index: number) {
		activeIndex = ((index % slides.length) + slides.length) % slides.length;
		resetAutoplay();
	}

	function next() {
		goTo(activeIndex + 1);
	}

	function resetAutoplay() {
		if (autoplayInterval) clearInterval(autoplayInterval);
		autoplayInterval = setInterval(next, 5000);
	}

	onMount(() => {
		resetAutoplay();
		return () => {
			if (autoplayInterval) clearInterval(autoplayInterval);
		};
	});
</script>

<div class="hero-carousel relative h-[min(85vh,700px)] w-full overflow-hidden md:h-[min(90vh,800px)]">
	<!-- Sliding track -->
	<div
		class="flex h-full transition-transform duration-700 ease-[cubic-bezier(0.4,0,0.2,1)]"
		style="transform: translateX(-{activeIndex * 100}%); width: {slides.length * 100}%;"
	>
		{#each slides as slide, i}
			<div class="relative h-full shrink-0 basis-full" aria-hidden={i !== activeIndex}>
				<!-- Background image -->
				<div
					class="absolute inset-0 bg-cover bg-center bg-no-repeat"
					style="background-image: url('{slide.image}');"
					role="img"
					aria-label="Industrial weighbridge and scale imagery"
				></div>
				<!-- Dark overlay -->
				<div
					class="absolute inset-0 bg-gradient-to-br from-black/75 via-black/60 to-black/70"
					aria-hidden="true"
				></div>
			</div>
		{/each}
	</div>

	<!-- Content overlay (single layer, keyed for animation) -->
	<div
		class="absolute inset-0 z-10 flex flex-col justify-center px-6 py-16 sm:px-10 md:max-w-[70%] md:px-16 lg:px-24"
	>
		<div class="w-full max-w-2xl">
			{#key activeIndex}
				{@const slide = slides[activeIndex]}
				<div class="space-y-5 sm:space-y-6">
					<!-- Accent line -->
					<div
						class="h-1 w-14 bg-[#FF9900] sm:w-16"
						in:fly={{ y: 20, duration: 500, delay: 0 }}
						out:fly={{ y: -20, duration: 300 }}
					></div>
					<!-- Headline -->
					<h1
						class="text-3xl font-extrabold uppercase leading-tight tracking-tight text-white sm:text-4xl md:text-5xl lg:text-6xl"
						style="font-family: 'Montserrat', sans-serif"
					>
						<span
							class="block"
							in:fly={{ y: 24, duration: 550, delay: 80 }}
							out:fly={{ y: -24, duration: 280 }}
						>
							{slide.headline}
						</span>
						<span
							class="mt-1 block text-[#FF9900]"
							in:fly={{ y: 24, duration: 550, delay: 150 }}
							out:fly={{ y: -24, duration: 280 }}
						>
							{slide.headlineAccent}
						</span>
					</h1>
					<!-- Description -->
					<p
						class="max-w-xl text-base leading-relaxed text-white/95 sm:text-lg md:text-xl"
						in:fly={{ y: 20, duration: 500, delay: 220 }}
						out:fly={{ y: -20, duration: 280 }}
					>
						{slide.description}
					</p>
					<!-- Buttons -->
					<div
						class="flex flex-col gap-4 sm:flex-row sm:gap-5"
						in:fly={{ y: 20, duration: 500, delay: 300 }}
						out:fly={{ y: -20, duration: 280 }}
					>
						<a
							href="/products"
							class="inline-flex h-12 shrink-0 items-center justify-center rounded-lg bg-[#FF9900] px-6 text-sm font-bold uppercase tracking-wide text-white transition-colors duration-200 hover:bg-[#e68a00] focus:outline-none"
						>
							Explore Catalog
						</a>
						<a
							href="/technical-specs"
							class="inline-flex h-12 shrink-0 items-center justify-center rounded-lg border-2 border-white bg-transparent px-6 text-sm font-bold uppercase tracking-wide text-white transition-colors duration-200 hover:bg-white/10 focus:outline-none"
						>
							Technical Specs
						</a>
					</div>
				</div>
			{/key}
		</div>
	</div>

	<!-- Dash indicators: bottom right, vertical -->
	<div
		class="absolute bottom-6 right-6 z-20 flex flex-col gap-3 md:bottom-8 md:right-8"
		role="tablist"
		aria-label="Carousel slides"
	>
		{#each slides as _, i}
			<button
				type="button"
				role="tab"
				aria-selected={i === activeIndex}
				aria-label="Go to slide {i + 1}"
				class="block shrink-0 rounded-sm transition-all duration-300 focus:outline-none {i === activeIndex
					? 'h-1 w-10 bg-[#FF9900] md:w-12'
					: 'h-0.5 w-6 bg-white/50 hover:bg-white/70 md:w-8'}"
				onclick={() => goTo(i)}
			></button>
		{/each}
	</div>
</div>
