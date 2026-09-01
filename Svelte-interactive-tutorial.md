# Svelte documentation


## Logics
### Example Svelte each-block for buttons with different colors

``` <script>
	const colors = ['red', 'orange', 'yellow', 'green', 'blue', 'indigo', 'violet'];
	let selected = $state(colors[0]);
</script>

<h1 style="color: {selected}">Pick a colour</h1>

<div>
	{#each colors as color, i}
	<button
		style="background: {color}"
		aria-label="{color}"
		aria-current={selected === color}
		onclick={() => selected = color}
	>{i + 1}</button>
	{/each}
</div>

<style>
	h1 {
		font-size: 2rem;
		font-weight: 700;
		transition: color 0.2s;
	}

	div {
		display: grid;
		grid-template-columns: repeat(7, 1fr);
		grid-gap: 5px;
		max-width: 400px;
	}

	button {
		aspect-ratio: 1;
		border-radius: 50%;
		background: var(--color, #fff);
		transform: translate(-2px,-2px);
		filter: drop-shadow(2px 2px 3px rgba(0,0,0,0.2));
		transition: all 0.1s;
		color: black;
		font-weight: 700;
		font-size: 2rem;
	}

	button[aria-current="true"] {
		transform: none;
		filter: none;
		box-shadow: inset 3px 3px 4px rgba(0,0,0,0.2);
	}
</style>
```

***

### Await blocks
#### Await block example:
<img width="465" height="281" alt="Screenshot 2026-09-01 at 15 15 26" src="https://github.com/user-attachments/assets/8081f0cf-44d2-4fbb-b9dc-4095eac8fd0c" />
<img width="411" height="304" alt="Screenshot 2026-09-01 at 15 15 16" src="https://github.com/user-attachments/assets/43f1f7ba-dab2-4321-9142-c125ca1c538e" />

***


## Events
### Input texts
<img width="416" height="319" alt="Screenshot 2026-09-01 at 15 43 39" src="https://github.com/user-attachments/assets/47ddc3b0-ba60-4032-b357-7d73f7c7662c" />
