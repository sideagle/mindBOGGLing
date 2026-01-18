<script>
  let board = [
    ["a", "b", "c", "d"],
    ["a", "b", "c", "d"],
    ["a", "b", "c", "d"],
    ["a", "b", "c", "d"],
  ];

  let dragging = false;
  let selectedTiles = [];
  let userWords = ["make a word buckaroo"];

  function startDrag(row, col) {
    dragging = true;
    selectedTiles = [[row, col]];
    console.log(selectedTiles);
  }

  function continueDrag(row, col) {
    if (dragging) {
      const last = selectedTiles[selectedTiles.length - 1];
      if (Math.abs(last[0] - row) <= 1 && Math.abs(last[1] - col) <= 1) {
        selectedTiles = [...selectedTiles, [row, col]];
      }
    }
  }

  function endDrag() {
    dragging = false;
    selectedTiles = [];
  }

  $: isSelected = (r, c) =>
    selectedTiles.some((tile) => tile[0] === r && tile[1] === c);

  document.addEventListener("pointerup", () => {
    if (dragging) endDrag();
  });
</script>

<div class="w-[100vw] h-[100vh] bg-gray-100 flex items-center justify-center">
  <div class="grid grid-cols-3 gap-4 w-3xl">
    <div class="col-span-2 grid grid-cols-4 grid-rows-4 gap-4">
      {#each board as row, rowIndex}
        {#each row as letter, letterIndex}
          <div
            class="border-2 border-slate-300 flex items-center justify-center uppercase aspect-square font-bold text-3xl select-none cursor-pointer {isSelected(
              rowIndex,
              letterIndex,
            )
              ? 'bg-red-300'
              : ''}"
            on:pointerdown={() => startDrag(rowIndex, letterIndex)}
            on:pointerenter={() => continueDrag(rowIndex, letterIndex)}
            on:pointerup={endDrag}
          >
            {letter}
          </div>
        {/each}
      {/each}
    </div>
    <div
      class="border-2 border-slate-300 flex flex-col items-center py-10 flex-1"
    >
      <h3 class="text-xl mb-5">Words Found</h3>
      {#each userWords as word}
        <span class="text-lg animate-pulse">{word}</span>
      {/each}
    </div>
  </div>
</div>
