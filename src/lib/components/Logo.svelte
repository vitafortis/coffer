<script lang="ts">
	/**
	 * Coffer: a keyhole in a ring, in Orbital's layout, with a key. The keyway is white with a thin
	 * garnet border. The key slides in and disappears behind the keyway, turns a half turn about its
	 * shaft, the ring lights up and the keyway glows as it unlocks, then it turns back and slides out. Still when `still`,
	 * or when motion is turned off; static/favicon.svg is the still frame (key half in).
	 */
	let { size = 28, still = false }: { size?: number; still?: boolean } = $props();
	// Gradient and mask ids must be unique per instance; the logo appears more than once on some pages.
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
		<!-- A soft light around the keyway while the key is in. -->
		<filter id="{id}-glow" x="-1" y="-1" width="3" height="3" color-interpolation-filters="sRGB">
			<feGaussianBlur stdDeviation="1.6" />
		</filter>
		<!-- The key is hidden where it's inside the lock: over the keyway, and left of its centre. -->
		<mask id="{id}-outside" maskUnits="userSpaceOnUse" x="0" y="0" width="32" height="32">
			<rect width="32" height="32" fill="#fff" />
			<rect width="16" height="32" fill="#000" />
			<path d="M16 10.9a2.7 2.7 0 0 1 1.45 4.98l.75 3.62a.8.8 0 0 1-.78.96h-2.84a.8.8 0 0 1-.78-.96l.75-3.62A2.7 2.7 0 0 1 16 10.9z" fill="#000" />
		</mask>
	</defs>
	<rect width="32" height="32" rx="8" fill="url(#{id}-tile)" />
	<rect x="0.5" y="0.5" width="31" height="31" rx="7.5" fill="none" stroke="#e46aa3" stroke-opacity="0.25" />
	<circle class={still ? 'ring-still' : 'ring'} cx="16" cy="16" r="10" fill="none" stroke="#e46aa3" stroke-width="1.5" />
	<!-- glow: the keyway's shape, blurred, lit while the key is in -->
	{#if !still}<path class="glow" d="M16 10.9a2.7 2.7 0 0 1 1.45 4.98l.75 3.62a.8.8 0 0 1-.78.96h-2.84a.8.8 0 0 1-.78-.96l.75-3.62A2.7 2.7 0 0 1 16 10.9z" fill="#f08ab8" stroke="#f08ab8" stroke-width="2.4" stroke-linejoin="round" filter="url(#{id}-glow)" />{/if}
	<!-- keyway: white, with a thin garnet border a hair away from it -->
	<path d="M16 10.9a2.7 2.7 0 0 1 1.45 4.98l.75 3.62a.8.8 0 0 1-.78.96h-2.84a.8.8 0 0 1-.78-.96l.75-3.62A2.7 2.7 0 0 1 16 10.9z" fill="none" stroke="#e46aa3" stroke-width="2.3" stroke-linejoin="round" />
	<path d="M16 10.9a2.7 2.7 0 0 1 1.45 4.98l.75 3.62a.8.8 0 0 1-.78.96h-2.84a.8.8 0 0 1-.78-.96l.75-3.62A2.7 2.7 0 0 1 16 10.9z" fill="none" stroke="#1e0b16" stroke-width="1.5" stroke-linejoin="round" />
	<path d="M16 10.9a2.7 2.7 0 0 1 1.45 4.98l.75 3.62a.8.8 0 0 1-.78.96h-2.84a.8.8 0 0 1-.78-.96l.75-3.62A2.7 2.7 0 0 1 16 10.9z" fill="#fff" />
	<!-- key: tip at the left, bit under the shaft, a collar, and the bow. Edged in the tile's colour. -->
	<g mask="url(#{id}-outside)">
		<g class={still ? 'key-still' : 'key'}>
			<!-- Turning about the shaft (y = 13.6) reads as scaling the key through a thin bar. -->
			<g class={still ? '' : 'turn'}>
				<g transform="translate(12 13.6) scale(0.85) translate(-12 -13.4)" fill="url(#{id}-key)" stroke="#1a0812" stroke-width="1" paint-order="stroke" stroke-linejoin="round">
					<path d="M12 13.4l1.3-1.2H21v2.4h-7.7z M13.8 14.6h3.4v2.6h-1.1v-1h-1.1v1h-1.2z" />
					<path d="M24.1 10.1a3.3 3.3 0 1 1 0 6.6 3.3 3.3 0 0 1 0-6.6zm0 2.1a1.2 1.2 0 1 0 0 2.4 1.2 1.2 0 0 0 0-2.4z" fill-rule="evenodd" />
					<path d="M20.6 12.2h1v2.4h-1z" />
				</g>
			</g>
		</g>
	</g>
</svg>

<style>
	/* One 6.4s cycle: slide in, turn, unlock, turn back, slide out. */
	.key,
	.turn,
	.ring,
	.glow {
		animation: 6.4s cubic-bezier(0.55, 0, 0.3, 1) infinite;
	}
	.key {
		animation-name: key;
	}
	.turn {
		transform-box: view-box;
		transform-origin: 0 13.6px;
		animation-name: turn;
	}
	.ring {
		animation-name: ring;
	}
	.glow {
		opacity: 0;
		animation-name: glow;
	}
	.key-still {
		transform: translateX(3.5px);
	}
	.ring-still {
		stroke-opacity: 0.45;
	}
	/* Out has the tip at the keyway's edge; in has it all the way in, with only the collar and bow showing. */
	@keyframes key {
		0%, 8% { transform: translateX(5.9px); }
		24%, 74% { transform: translateX(1.1px); }
		90%, 100% { transform: translateX(5.9px); }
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
	/* Fades in as the key seats, brightest while it turns, gone as it comes out. */
	@keyframes glow {
		0%, 18% { opacity: 0; }
		26% { opacity: 0.55; }
		42%, 58% { opacity: 1; }
		70% { opacity: 0.55; }
		82%, 100% { opacity: 0; }
	}
	@keyframes ring {
		0%, 38% { stroke-opacity: 0.45; }
		44%, 58% { stroke-opacity: 1; }
		66%, 100% { stroke-opacity: 0.45; }
	}
	@media (prefers-reduced-motion: reduce) {
		.key {
			animation: none;
			transform: translateX(3.5px);
		}
		.turn {
			animation: none;
		}
		.ring {
			animation: none;
			stroke-opacity: 0.45;
		}
		.glow {
			animation: none;
			opacity: 0;
		}
	}
</style>
