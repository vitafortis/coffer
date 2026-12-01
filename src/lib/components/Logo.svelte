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
		<!-- What's left of the keyhole's centre is inside the lock. -->
		<clipPath id="{id}-outside"><rect x="16" y="0" width="16" height="32" /></clipPath>
	</defs>
	<rect width="32" height="32" rx="8" fill="url(#{id}-tile)" />
	<rect x="0.5" y="0.5" width="31" height="31" rx="7.5" fill="none" stroke="#e46aa3" stroke-opacity="0.25" />
	<circle class={still ? 'ring-still' : 'ring'} cx="16" cy="16" r="10" fill="none" stroke="#e46aa3" stroke-width="1.5" />
	<!-- keyhole -->
	<circle cx="16" cy="14.2" r="2.7" fill="#fff" />
	<path d="M14.6 15.6h2.8l.9 5h-4.6z" fill="#fff" />
	<!-- key: blade toward the keyhole, bow on the right -->
	<g clip-path="url(#{id}-outside)">
		<g class={still ? 'key-still' : 'key'}>
			<!-- Turning about the shaft (y = 14.25) reads as scaling the key through zero height. -->
			<g class={still ? '' : 'turn'}>
				<path d="M18.4 13.5h6v1.5h-6z" fill="url(#{id}-key)" />
				<path d="M19.2 15h1.3v1.6h-1.3zM21.2 15h1v1.1h-1z" fill="#e46aa3" />
				<path d="M18.4 13.5l-.6.75.6.75z" fill="#f7b3d2" />
				<circle cx="26.4" cy="14.25" r="2.6" fill="url(#{id}-key)" />
				<circle cx="26.4" cy="14.25" r="0.95" fill="#1f0c17" />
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
		transform-origin: 0 14.25px;
		animation-name: turn;
	}
	.ring {
		animation-name: ring;
	}
	.key-still {
		transform: translateX(-3.6px);
	}
	.ring-still {
		stroke-opacity: 0.45;
	}
	@keyframes key {
		0%, 8% { transform: translateX(0); }
		24%, 74% { transform: translateX(-5.4px); }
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
			transform: translateX(-3.6px);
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
