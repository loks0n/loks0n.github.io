<!-- Velázquez, "Juan de Pareja" (1650), Met Open Access / CC0. It arrives washed
     pale and resolves to its true colour, the only colour in the essay. Wordless. -->
<script lang="ts">
  import portrait from "./juan-de-pareja.jpg?enhanced";
</script>

<div aria-hidden="true">
  <enhanced:img class="plate" src={portrait} alt="Juan de Pareja, painted by Velázquez in 1650" />
</div>

<style>
  .plate {
    height: 20rem;
    object-fit: cover;
    object-position: 50% 22%;
    animation: resolve linear both;
    animation-timeline: view();
    animation-range: entry 35% cover 80%;
  }

  @keyframes resolve {
    from {
      filter: brightness(1.85) saturate(0) contrast(0.86);
    }
    to {
      filter: none;
    }
  }

  @supports not (animation-timeline: view()) {
    .plate {
      animation: none;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .plate {
      animation: none;
    }
  }
</style>
