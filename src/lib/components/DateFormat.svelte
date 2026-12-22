<script lang="ts">
  let { date }: { date: string } = $props();

  const text = $derived(
    new Date(date).toLocaleDateString("en-GB", {
      day: "numeric",
      month: "short",
      year: "numeric",
      timeZone: "UTC",
    }),
  );
</script>

<time datetime={date}>{text}</time>
