<script lang="ts">
  import katex from 'katex';
  import 'katex/dist/katex.min.css';

  export let formula: string;
  export let displayMode: boolean = false;

  let html = '';

  $: {
    try {
      html = katex.renderToString(formula, {
        throwOnError: false,
        displayMode,
      });
    } catch (e) {
      html = formula;
    }
  }
</script>

<span class="math" class:display={displayMode}>{@html html}</span>

<style>
  .math {
    font-size: 1em;
  }
  .math.display {
    display: block;
    text-align: center;
    margin: 0.5em 0;
  }
</style>
