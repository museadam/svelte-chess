<script lang="ts">

	import '$lib/assets/pieces.css';
	import './menu.css';

	import { tick } from 'svelte';
	import ChessBoard from '$routes/ChessBoard.svelte';
	import type { MoveHistory, SquareOnBoard } from '$types/board.ts';

	import { setBoard } from '$src/lib/utils/board';
	import { calcMoves } from '$lib/utils/moves/validate';
	import { notifications } from '$src/store/notifications/notifications';
	// import PieceSpiral from './PieceSpiral.svelte';
	// import { findBestMove } from '$src/lib/utils/minmax';
	let startBoard: SquareOnBoard[] = $state.raw(setBoard());
	let board: SquareOnBoard[] = $state(setBoard());
	// let botBoard: SquareOnBoard[] = $state(setBoard());
	let moveHistory: MoveHistory[] = $state([]);

	// $inspect(board);
	// $inspect(moveHistory);


	let myKillsArr = $state<string[]>([]);


	let theirKillsArr = $state<string[]>([]);
	let startGame = $state(false);
	let cpu = $state(false);
	let botVsBot = $state(false);
	let gameOver = $state(false);

	async function restartGame() {


		myKillsArr = [];
		theirKillsArr = [];
		board = startBoard;
		// botBoard = startBoard;
		// calcMoves(board);
		calcMoves(board, []);
	}

	async function handleKill(event: CustomEvent) {
		// event.preventDefault();
		// console.log(event);
		let tempKills;
		tempKills = event.detail.killBy;
		if (tempKills === 'white') {
			myKillsArr.push(event.detail.kill);

		} else {
			theirKillsArr.push(event.detail.kill);

		}
		if (event.detail.kill === 'black-king') {
			// alert('YOU WIN!');
			// await tick();
			notifications.success('YOU WIN!', 2000);
			await tick();

			gameOver = true;

			restartGame();
		} else if (event.detail.kill === 'white-king') {
			// alert('YOU LOSE!');
			// await tick();
			notifications.danger('YOU LOSE!', 2000);
			await tick();
			gameOver = true;
			restartGame();
		}
	}
	async function setBoardCoords() {
		await tick();
		const squares = document.querySelectorAll('.chess-row');
		// Loop through each square and add its position to the board object
		// console.log(squares);
		// console.log('squares');

		squares.forEach((square) => {
			// Get the position of the square relative to the screen
			const rect = square.getBoundingClientRect();
			// Calculate the top-left corner of the square
			const x = rect.left + window.pageXOffset;
			const y = rect.top + window.pageYOffset;

			// Get the row and column of the square
			const row = square.ariaLabel;

			// Add the position to the board object
			const coordinates = { x, y };
			// convert str to num to stop type errors
			// console.log(coordinates);
			// console.log('coordinates');

			if (row) board[+row] = { ...board[+row], coordinates };
			if (row) startBoard[+row] = { ...startBoard[+row], coordinates };
			// console.log(row);
			// console.log('row');

			// if (row) botBoard[+row] = { ...botBoard[+row], coordinates };
		});
		// calcMoves(board, []);
	}
	// $effect(() => {});

	const modes = [
		{ title: 'Player vs Player', description: 'Share a board on this device', icon: '♙' },
		{ title: 'Player vs CPU', description: 'Challenge the computer', icon: '♞' },
		{ title: 'CPU vs CPU', description: 'Watch two computers play', icon: '♜' }
	];
	let mode = $state(0);
	let match = $state(0);

	async function begin(index: number) {
		mode = index;
		cpu = index === 1;
		botVsBot = index === 2;
		gameOver = false;
		startBoard = setBoard();
		restartGame();
		moveHistory = [];
		match += 1;
		startGame = true;
		await setBoardCoords();
	}
</script>

<svelte:head><title>{startGame ? modes[mode].title : 'Play chess'} · Chess Club</title></svelte:head>

{#snippet score(side: string, captures: string[])}
	<div class="score-strip">
		<strong><i class:white-side={side === 'White'}></i>{side}</strong>
		<span class="captures" aria-hidden="true">{#each captures as piece}<span class={piece}></span>{/each}</span>
		<small>{captures.length} {captures.length === 1 ? 'capture' : 'captures'}</small>
	</div>
{/snippet}

{#if startGame}
	<section class="match">
		<header class="match-tools">
			<button onclick={() => startGame = false}>← Menu</button>
			<button onclick={() => begin(mode)}>Restart ↻</button>
		</header>
		<h1>{modes[mode].title}</h1>
		{@render score('Black', theirKillsArr)}
		{#key match}
			<ChessBoard bind:board bind:moveHistory {cpu} {botVsBot} {gameOver} on:kills={handleKill} />
		{/key}
		{@render score('White', myKillsArr)}
	</section>
{:else}
	<section class="club-menu">
		<div class="club-poster">
			<h1>Chess<br/><em>Club</em></h1>
			<div class="knight-print" aria-hidden="true">♞</div>
		</div>
		<div class="mode-panel">
			<h2>Choose a game</h2>
			{#each modes as option, index}
				<button class="mode" onclick={() => begin(index)}>
					<span class="piece-icon" aria-hidden="true">{option.icon}</span>
					<span><strong>{option.title}</strong><small>{option.description}</small></span>
					<span class="arrow" aria-hidden="true">↗</span>
				</button>
			{/each}
		</div>
	</section>
{/if}
