<script lang="ts">
	/**
	 * Coffer: a keyhole in a ring, in Orbital's layout. A garnet key slides in (its tip disappears
	 * into the keyhole), turns a half turn about its shaft (the bow goes edge-on and the teeth come
	 * round to the top), the ring lights up as it unlocks, then it turns back and slides out. Still
	 * when `still`, or when motion is turned off; static/favicon.svg is the still frame (key half in).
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
			<stop offset="0" stop-color="#f7b3d2" />
			<stop offset="1" stop-color="#e46aa3" />
		</linearGradient>
		<!-- The key is hidden where it's inside the lock: over the keyhole, and left of its centre. -->
		<mask id="{id}-outside" maskUnits="userSpaceOnUse" x="0" y="0" width="32" height="32">
			<rect width="32" height="32" fill="#fff" />
			<rect width="16" height="32" fill="#000" />
			<path d="M16 10.6a3 3 0 0 1 1.55 5.57l.85 4.2a.9.9 0 0 1-.88 1.08h-3.04a.9.9 0 0 1-.88-1.08l.85-4.2A3 3 0 0 1 16 10.6z" fill="#000" stroke="#000" stroke-width="0.5" />
		</mask>
	</defs>
	<rect width="32" height="32" rx="8" fill="url(#{id}-tile)" />
	<rect x="0.5" y="0.5" width="31" height="31" rx="7.5" fill="none" stroke="#e46aa3" stroke-opacity="0.25" />
	<circle class={still ? 'ring-still' : 'ring'} cx="16" cy="16" r="10" fill="none" stroke="#e46aa3" stroke-width="1.5" />
	<!-- keyhole: a round head and a tapered slot, one smooth shape, centred in the ring -->
	<path d="M16 10.6a3 3 0 0 1 1.55 5.57l.85 4.2a.9.9 0 0 1-.88 1.08h-3.04a.9.9 0 0 1-.88-1.08l.85-4.2A3 3 0 0 1 16 10.6z" fill="#fff" />
	<!-- key: blade toward the keyhole, bow on the right -->
	<g mask="url(#{id}-outside)">
		<g class={still ? 'key-still' : 'key'}>
			<!-- Turning about the shaft (y = 13.7) reads as scaling the key through a thin bar. -->
			<g class={still ? '' : 'turn'} fill="url(#{id}-key)">
				<path d="M20 12.85h5.6v1.7H20l-.75-.85z" />
				<path d="M20.9 14.5h2.4v1.7h-.8v-.6h-.8v.6h-.8z" />
				<path d="M27.9 11.2a2.9 2.9 0 1 1 0 5.8 2.9 2.9 0 0 1 0-5.8zm0 1.95a.95.95 0 1 0 0 1.9.95.95 0 0 0 0-1.9z" fill-rule="evenodd" />
			</g>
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
		transform-origin: 0 13.7px;
		animation-name: turn;
	}
	.ring {
		animation-name: ring;
	}
	.key-still {
		transform: translateX(-3px);
	}
	.ring-still {
		stroke-opacity: 0.45;
	}
	@keyframes key {
		0%, 8% { transform: translateX(0); }
		24%, 74% { transform: translateX(-5.6px); }
		90%, 100% { transform: translateX(0); }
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
			transform: translateX(-3px);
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
