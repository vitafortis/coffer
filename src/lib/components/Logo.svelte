<script lang="ts">
	/**
	 * Coffer: a keyhole in a ring, in Orbital's layout, with a key. The key slides into the keyhole
	 * (staying in front of it, edged in the tile's colour so it reads against the white), turns a
	 * half turn about its shaft, the ring lights up as it unlocks, then it turns back and slides out.
	 * Still when `still`, or when motion is turned off; static/favicon.svg is the still frame (key in).
	 */
	let { size = 28, still = false }: { size?: number; still?: boolean } = $props();
	// Gradient ids must be unique per instance; the logo appears more than once on some pages.
	const id = $props.id();
</script>

<svg width={size} height={size} viewBox="0 0 32 32" aria-hidden="true" class="shrink-0">
	<defs>
		<linearGradient id="{id}-tile" x1="0" y1="0" x2="1" y2="1">
			<stop offset="0" stop-color="#2a0f1e" />
			<stop offset="1" stop-color="#12060d" />
		</linearGradient>
		<linearGradient id="{id}-key" x1="0" y1="0" x2="0" y2="1">
			<stop offset="0" stop-color="#f9c0da" />
			<stop offset="1" stop-color="#e05c9b" />
		</linearGradient>
	</defs>
	<rect width="32" height="32" rx="8" fill="url(#{id}-tile)" />
	<rect x="0.5" y="0.5" width="31" height="31" rx="7.5" fill="none" stroke="#e46aa3" stroke-opacity="0.25" />
	<circle class={still ? 'ring-still' : 'ring'} cx="16" cy="16" r="10" fill="none" stroke="#e46aa3" stroke-width="1.5" />
	<!-- keyhole: a round head and a tapered slot, left of centre so it and the key sit in the ring together -->
	<path d="M13.4 10a3.4 3.4 0 0 1 1.8 6.3l.95 4.7a1 1 0 0 1-.98 1.2h-3.54a1 1 0 0 1-.98-1.2l.95-4.7A3.4 3.4 0 0 1 13.4 10z" fill="#fff" />
	<!-- key: tip at the left, bit under the shaft, a collar, and the bow. Edged in the tile's colour. -->
	<g class={still ? 'key-still' : 'key'}>
		<!-- Turning about the shaft (y = 13.4) reads as scaling the key through a thin bar. -->
		<g class={still ? '' : 'turn'} fill="url(#{id}-key)" stroke="#1a0812" stroke-width="1" paint-order="stroke" stroke-linejoin="round">
			<path d="M12 13.4l1.3-1.2H21v2.4h-7.7z M13.8 14.6h3.4v2.6h-1.1v-1h-1.1v1h-1.2z" />
			<path d="M24.1 10.1a3.3 3.3 0 1 1 0 6.6 3.3 3.3 0 0 1 0-6.6zm0 2.1a1.2 1.2 0 1 0 0 2.4 1.2 1.2 0 0 0 0-2.4z" fill-rule="evenodd" />
			<path d="M20.6 12.2h1v2.4h-1z" />
		</g>
	</g>
</svg>

<style>
	/* One 6.4s cycle: slide in, turn, unlock, turn back, slide out. */
	.key,
	.turn,
	.ring {
		animation: 6.4s cubic-bezier(0.55, 0, 0.3, 1) infinite;
	}
	.key {
		animation-name: key;
	}
	.turn {
		transform-box: view-box;
		transform-origin: 0 13.4px;
		animation-name: turn;
	}
	.ring {
		animation-name: ring;
	}
	.key-still {
		transform: translateX(1.2px);
	}
	.ring-still {
		stroke-opacity: 0.45;
	}
	/* Out has the tip just clear of the keyhole; in has it at the keyhole's centre. */
	@keyframes key {
		0%, 8% { transform: translateX(4.4px); }
		24%, 74% { transform: translateX(1.2px); }
		90%, 100% { transform: translateX(4.4px); }
	}
	/* Edge-on, a key is still a thin bar: it flips from 0.14 to -0.14 rather than through 0. */
	@keyframes turn {
		0%, 30% { transform: scaleY(1); animation-timing-function: ease-in; }
		36% { transform: scaleY(0.14); animation-timing-function: step-end; }
		36.01% { transform: scaleY(-0.14); animation-timing-function: ease-out; }
		42%, 58% { transform: scaleY(-1); animation-timing-function: ease-in; }
		63% { transform: scaleY(-0.14); animation-timing-function: step-end; }
		63.01% { transform: scaleY(0.14); animation-timing-function: ease-out; }
		68%, 100% { transform: scaleY(1); }
	}
	@keyframes ring {
		0%, 38% { stroke-opacity: 0.45; }
		44%, 58% { stroke-opacity: 1; }
		66%, 100% { stroke-opacity: 0.45; }
	}
	@media (prefers-reduced-motion: reduce) {
		.key {
			animation: none;
			transform: translateX(1.2px);
		}
		.turn {
			animation: none;
		}
		.ring {
			animation: none;
			stroke-opacity: 0.45;
		}
	}
</style>
