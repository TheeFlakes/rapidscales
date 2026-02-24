<script lang="ts">
	function handleSubmit(e: Event) {
		e.preventDefault();
		// Form submission logic can be added here
	}
</script>

<svelte:head>
	<title>Contact & Quote | RAPIDSCALES</title>
</svelte:head>

<div class="min-h-screen bg-[#F8F8F8]">
	<div class="mx-auto max-w-7xl px-4 py-8 sm:px-6 sm:py-10 lg:px-8">
		<!-- Breadcrumbs -->
		<nav class="mb-8" aria-label="Breadcrumb">
			<ol class="flex items-center gap-2 text-sm text-[#4A5568]">
				<li><a href="/" class="transition-colors hover:text-[#FF9900] focus:outline-none">Home</a></li>
				<li aria-hidden="true">/</li>
				<li class="font-medium text-[#1A202C]">Contact & Quote</li>
			</ol>
		</nav>

		<!-- Hero -->
		<div class="mb-10 sm:mb-12">
			<h1
				class="text-3xl font-bold text-[#1A202C] sm:text-4xl lg:text-5xl"
				style="font-family: 'Montserrat', sans-serif"
			>
				Industrial Weighing Solutions
			</h1>
			<p class="mt-4 max-w-2xl text-base leading-relaxed text-[#4A5568] sm:text-lg">
				Partner with RapidScales for high-precision B2B weighing systems. Our experts are ready to assist
				with technical specifications, volume quotes, and custom engineering.
			</p>
		</div>

		<!-- Main content: Two columns -->
		<div class="grid gap-8 lg:grid-cols-[1fr,400px] xl:grid-cols-[1fr,440px]">
			<!-- Left: Form -->
			<div class="rounded-xl bg-white p-6 shadow-sm sm:p-8">
				<div class="mb-6 flex items-center gap-3">
					<div
						class="flex h-12 w-12 shrink-0 items-center justify-center rounded-lg bg-[#FF9900]/10"
						aria-hidden="true"
					>
						<svg class="h-6 w-6 text-[#FF9900]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"
							/>
						</svg>
					</div>
					<h2 class="text-xl font-bold text-[#1A202C] sm:text-2xl">Request a Precision Quote</h2>
				</div>

				<form onsubmit={handleSubmit} class="space-y-6">
					<div>
						<label for="fullname" class="mb-2 block text-xs font-semibold uppercase tracking-wide text-[#4A5568]">
							Full Name
						</label>
						<input
							id="fullname"
							type="text"
							name="fullname"
							placeholder="Johnathan Miller"
							class="w-full rounded-lg border border-[#E2E8F0] bg-[#F7FAFC] px-4 py-3 text-[#1A202C] placeholder-[#A0AEC0] transition-colors focus:border-[#FF9900] focus:outline-none focus:ring-1 focus:ring-[#FF9900]"
						/>
					</div>
					<div>
						<label for="email" class="mb-2 block text-xs font-semibold uppercase tracking-wide text-[#4A5568]">
							Work Email
						</label>
						<input
							id="email"
							type="email"
							name="email"
							placeholder="j.miller@company.com"
							class="w-full rounded-lg border border-[#E2E8F0] bg-[#F7FAFC] px-4 py-3 text-[#1A202C] placeholder-[#A0AEC0] transition-colors focus:border-[#FF9900] focus:outline-none focus:ring-1 focus:ring-[#FF9900]"
						/>
					</div>
					<div>
						<label for="company" class="mb-2 block text-xs font-semibold uppercase tracking-wide text-[#4A5568]">
							Company Name
						</label>
						<input
							id="company"
							type="text"
							name="company"
							placeholder="Industrial Manufacturing Ltd"
							class="w-full rounded-lg border border-[#E2E8F0] bg-[#F7FAFC] px-4 py-3 text-[#1A202C] placeholder-[#A0AEC0] transition-colors focus:border-[#FF9900] focus:outline-none focus:ring-1 focus:ring-[#FF9900]"
						/>
					</div>
					<div>
						<label for="industry" class="mb-2 block text-xs font-semibold uppercase tracking-wide text-[#4A5568]">
							Industry Type
						</label>
						<select
							id="industry"
							name="industry"
							class="w-full appearance-none rounded-lg border border-[#E2E8F0] bg-[#F7FAFC] px-4 py-3 pr-10 text-[#1A202C] transition-colors focus:border-[#FF9900] focus:outline-none focus:ring-1 focus:ring-[#FF9900]"
						>
							<option value="">Select Industry</option>
							<option value="logistics">Logistics & Transport</option>
							<option value="manufacturing">Manufacturing</option>
							<option value="mining">Mining & Aggregate</option>
							<option value="retail">Retail</option>
							<option value="laboratory">Laboratory</option>
							<option value="other">Other</option>
						</select>
					</div>
					<div>
						<label for="requirements" class="mb-2 block text-xs font-semibold uppercase tracking-wide text-[#4A5568]">
							Project Requirements
						</label>
						<textarea
							id="requirements"
							name="requirements"
							rows="4"
							placeholder="Briefly describe your weighing needs (e.g., load capacity, environmental conditions, integration requirements)..."
							class="w-full resize-y rounded-lg border border-[#E2E8F0] bg-[#F7FAFC] px-4 py-3 text-[#1A202C] placeholder-[#A0AEC0] transition-colors focus:border-[#FF9900] focus:outline-none focus:ring-1 focus:ring-[#FF9900]"
						></textarea>
					</div>

					<button
						type="submit"
						class="flex w-full items-center justify-center gap-2 rounded-lg bg-[#FF9900] px-6 py-4 text-sm font-bold uppercase tracking-wide text-white transition-colors hover:bg-[#e68a00] focus:outline-none focus:ring-2 focus:ring-[#FF9900] focus:ring-offset-2 sm:w-auto"
					>
						<svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"
							/>
						</svg>
						Submit Quote Request
					</button>

					<div class="flex flex-wrap items-center justify-between gap-4 pt-2">
						<span class="text-sm text-[#4A5568]">Guaranteed response within 24 business hours.</span>
						<span class="flex items-center gap-2 text-sm text-[#22C55E]">
							<svg class="h-5 w-5" fill="currentColor" viewBox="0 0 20 20">
								<path
									fill-rule="evenodd"
									d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
									clip-rule="evenodd"
								/>
							</svg>
							Secure SSL Encryption
						</span>
					</div>
				</form>
			</div>

			<!-- Right: Contact cards -->
			<div class="space-y-6">
				<!-- Direct Sales -->
				<div class="rounded-xl bg-white p-6 shadow-sm">
					<div class="flex gap-4">
						<div
							class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-[#E2E8F0]"
							aria-hidden="true"
						>
							<svg class="h-6 w-6 text-[#FF9900]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="2"
									d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"
								/>
							</svg>
						</div>
						<div>
							<h3 class="text-lg font-bold text-[#1A202C]">Direct Sales</h3>
							<p class="mt-1 text-sm text-[#4A5568]">
								For new systems, upgrades, and volume quotes.
							</p>
							<a
								href="tel:+18005550199"
								class="mt-2 block text-lg font-bold text-[#1A202C] transition-colors hover:text-[#FF9900]"
							>
								+1 (800) 555-0199
							</a>
						</div>
					</div>
				</div>

				<!-- Technical Support -->
				<div class="rounded-xl bg-white p-6 shadow-sm">
					<div class="flex gap-4">
						<div
							class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-[#E2E8F0]"
							aria-hidden="true"
						>
							<svg class="h-6 w-6 text-[#FF9900]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="2"
									d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z"
								/>
							</svg>
						</div>
						<div>
							<h3 class="text-lg font-bold text-[#1A202C]">Technical Support</h3>
							<p class="mt-1 text-sm text-[#4A5568]">
								Calibration, repairs, and technical inquiries.
							</p>
							<a
								href="tel:+18005550200"
								class="mt-2 block text-lg font-bold text-[#1A202C] transition-colors hover:text-[#FF9900]"
							>
								+1 (800) 555-0200
							</a>
						</div>
					</div>
				</div>

				<!-- Global Headquarters -->
				<div class="overflow-hidden rounded-xl bg-white shadow-sm">
					<div class="p-6">
						<div class="flex gap-4">
							<div
								class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-[#E2E8F0]"
								aria-hidden="true"
							>
								<svg class="h-6 w-6 text-[#FF9900]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
									/>
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
									/>
								</svg>
							</div>
							<div>
								<h3 class="text-lg font-bold text-[#1A202C]">Global Headquarters</h3>
								<p class="mt-1 text-sm text-[#4A5568]">
									742 Precision Way, Industrial Park West<br />
									Houston, TX 77002, United States
								</p>
							</div>
						</div>
					</div>
					<div class="relative aspect-video w-full bg-[#E2E8F0]">
						<a
							href="https://maps.google.com/?q=742+Precision+Way+Houston+TX+77002"
							target="_blank"
							rel="noopener noreferrer"
							class="absolute inset-0 flex items-center justify-center"
						>
							<!-- Map placeholder - can be replaced with embedded Google Maps iframe -->
							<div
								class="flex h-full w-full items-center justify-center bg-gradient-to-br from-[#CBD5E0] to-[#E2E8F0]"
								aria-hidden="true"
							>
								<div class="text-center">
									<div class="mx-auto mb-2 flex h-12 w-12 items-center justify-center rounded-full bg-[#FF9900] text-white">
										<svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24">
											<path
												d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"
											/>
										</svg>
									</div>
									<span class="text-sm font-medium text-[#4A5568]">Houston, TX</span>
								</div>
							</div>
						</a>
						<a
							href="https://maps.google.com/?q=742+Precision+Way+Houston+TX+77002"
							target="_blank"
							rel="noopener noreferrer"
							class="absolute bottom-3 right-3 rounded bg-white px-3 py-2 text-xs font-semibold text-[#FF9900] shadow transition-colors hover:bg-[#FF9900] hover:text-white"
						>
							View Full Map
						</a>
					</div>
				</div>

				<!-- WhatsApp -->
				<a
					href="https://wa.me/18005550199"
					target="_blank"
					rel="noopener noreferrer"
					class="flex w-full items-center justify-center gap-3 rounded-xl bg-[#25D366] px-6 py-4 font-semibold text-white transition-colors hover:bg-[#20BD5A] focus:outline-none focus:ring-2 focus:ring-[#25D366] focus:ring-offset-2"
				>
					<svg class="h-6 w-6" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
						<path
							d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
						/>
					</svg>
					Chat via WhatsApp
				</a>
			</div>
		</div>

		<!-- Certifications -->
		<section class="mt-16 border-t border-[#E2E8F0] pt-12">
			<h2 class="mb-8 text-center text-xs font-semibold uppercase tracking-widest text-[#9CA3AF]">
				Certified for Global Standards
			</h2>
			<div
				class="flex flex-wrap items-center justify-center gap-8 sm:gap-12 md:gap-16"
				role="list"
				aria-label="Certifications"
			>
				<div class="flex flex-col items-center gap-2">
					<div class="flex h-12 w-12 items-center justify-center text-[#9CA3AF]" aria-hidden="true">
						<svg class="h-10 w-10" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="1.5"
								d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"
							/>
						</svg>
					</div>
					<span class="text-xs font-medium text-[#6B7280]">ISO 9001:2015</span>
				</div>
				<div class="flex flex-col items-center gap-2">
					<div class="flex h-12 w-12 items-center justify-center text-[#9CA3AF]" aria-hidden="true">
						<svg class="h-10 w-10" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="1.5"
								d="M3 6l3 1m0 0l-3 9a5.002 5.002 0 006.001 0M6 7l3 9M6 7l6-2m6 2l3-1m-3 1l-3 9a5.002 5.002 0 006.001 0M18 7l3 9m-3-9l-6-2m0-2v2m0 16V5m0 16H9m3 0h3"
							/>
						</svg>
					</div>
					<span class="text-xs font-medium text-[#6B7280]">Weights & Measures</span>
				</div>
				<div class="flex flex-col items-center gap-2">
					<div class="flex h-12 w-12 items-center justify-center text-[#9CA3AF]" aria-hidden="true">
						<svg class="h-10 w-10" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="1.5"
								d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"
							/>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="1.5"
								d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"
							/>
						</svg>
					</div>
					<span class="text-xs font-medium text-[#6B7280]">OIML Compliant</span>
				</div>
				<div class="flex flex-col items-center gap-2">
					<div class="flex h-12 w-12 items-center justify-center text-[#9CA3AF]" aria-hidden="true">
						<svg class="h-10 w-10" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="1.5"
								d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
							/>
						</svg>
					</div>
					<span class="text-xs font-medium text-[#6B7280]">NTEP Approved</span>
				</div>
				<div class="flex flex-col items-center gap-2">
					<div class="flex h-12 w-12 items-center justify-center text-[#9CA3AF]" aria-hidden="true">
						<svg class="h-10 w-10" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="1.5"
								d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"
							/>
						</svg>
					</div>
					<span class="text-xs font-medium text-[#6B7280]">Industry 4.0 Ready</span>
				</div>
			</div>
		</section>
	</div>
</div>
