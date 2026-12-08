<script lang="ts">
	interface Props {
		checked: boolean;
		label: string;
		disabled?: boolean;
		onchange: (next: boolean) => void;
	}

	let { checked, label, disabled = false, onchange }: Props = $props();
</script>

<button
	type="button"
	class="toggle"
	class:on={checked}
	role="switch"
	aria-checked={checked}
	aria-label={label}
	{disabled}
	onclick={() => onchange(!checked)}
>
	<span class="knob" aria-hidden="true"></span>
</button>

<style>
	.toggle {
		position: relative;
		flex-shrink: 0;
		width: 36px;
		min-width: 36px;
		height: 20px;
		padding: 0;
		border: 1px solid var(--border-default);
		border-radius: 10px;
		background: var(--bg-elevated);
		cursor: pointer;
		transition: background-color var(--transition-fast), border-color var(--transition-fast);
	}

	.toggle:hover:not(:disabled) {
		border-color: var(--text-muted);
	}

	.toggle.on {
		background: var(--text-primary);
		border-color: var(--text-primary);
	}

	.knob {
		position: absolute;
		top: 2px;
		left: 2px;
		width: 14px;
		height: 14px;
		border-radius: 50%;
		background: var(--text-muted);
		transition: transform var(--transition-normal), background-color var(--transition-fast);
	}

	.toggle.on .knob {
		transform: translateX(16px);
		background: var(--bg-base);
	}

	.toggle:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	@media (prefers-reduced-motion: reduce) {
		.toggle,
		.knob {
			transition: none;
		}
	}
</style>
