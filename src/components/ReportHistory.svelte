<script lang="ts">
  import history from "virtual:report-history";
  export let reportPath: string;

  const repository = "https://github.com/ranked-vote/stv.vote";

  $: report = history[reportPath];
</script>

{#if report}
  <p class="report-history">
    Added <a href={`${repository}/commit/${report.added.commit}`}><time datetime={report.added.date}>{report.added.date}</time></a>
    · Last updated <a href={`${repository}/commit/${report.updated.commit}`}><time datetime={report.updated.date}>{report.updated.date}</time></a>
  </p>
{/if}

<style>
  .report-history {
    color: var(--muted);
    font-size: 0.875rem;
  }

  .report-history a {
    color: inherit;
    text-decoration: underline;
  }
</style>
