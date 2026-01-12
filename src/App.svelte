<script lang="ts">
  import { Ticket, MonitorPlay, MapPin, TriangleAlert } from '@lucide/svelte';
</script>

<div class="flex flex-col h-full mx-auto relative max-md:pb-14">
  <header class="flex sticky top-0 z-20 items-center shrink-0 bg-linear-to-r from-background-light/90 via-background-dark/90 to-background-darker border-b border-border-subtle">
    <div class="md:flex items-center md:gap-1.5 p-2 px-4">
      <div class="font-primary font-bold text-xl tracking-wide max-md:text-lg bg-[linear-gradient(var(--gradient-text))] bg-clip-text text-transparent">WORLD<span class="text-primary bg-none">.</span>DIRT</div>
      <div class="text-[0.65rem] text-text-subtle uppercase tracking-tight flex items-center gap-1.5 max-md:text-[0.55rem] md:pt-1">
        powered by
        <img src="https://dirthub.tech/app/livemap/images/dirthub-logo.svg" alt="DirtHub" class="h-5 opacity-70 max-md:h-3.5 mb-1">
      </div>
    </div>
    <nav class="hidden md:flex items-center gap-1 ml-auto mr-4">
      <a href="#drivers" class="px-3 py-1.5 font-primary text-xs font-medium tracking-widest uppercase text-text-subtle no-underline transition-all duration-300 hover:text-primary">Drivers</a>
      <a href="#event-map" class="px-3 py-1.5 font-primary text-xs font-medium tracking-widest uppercase text-text-subtle no-underline transition-all duration-300 hover:text-primary">Event Map</a>
      <a href="#videos" class="px-3 py-1.5 font-primary text-xs font-medium tracking-widest uppercase text-text-subtle no-underline transition-all duration-300 hover:text-primary">Videos</a>
    </nav>
    <a href="#redeem" class="flex items-center gap-2 bg-primary/15 border max-md:ml-auto max-md:mr-4 border-primary text-primary px-4 py-4 font-primary text-xs font-semibold tracking-widest uppercase no-underline transition-all duration-300 hover:bg-primary hover:text-background-darker max-md:px-3 max-md:py-2 max-md:text-[0.65rem]">
      <Ticket class="w-4 h-4 max-md:w-3.5 max-md:h-3.5" />
      Redeem Ticket
    </a>
  </header>

  <main class="flex-1 flex flex-col items-center min-h-screen bg-[url('/KOH_BG.jpg')] bg-cover bg-center bg-no-repeat relative max-md:px-4 pb-36">
    <div class="absolute inset-0 bg-linear-to-tr from-background-darker to-background-darker/75"></div>

    <!-- Center content -->
    <div class="container mx-auto flex-1 flex flex-col md:flex-row justify-space-between items-center gap-8 max-md:gap-6 mb-40">
      <!-- Logo section -->
      <div class="relative z-10 flex flex-col items-center text-center xl:-ml-18 2xl:-ml-24">
        <div class="w-full md:max-w-[50vw]">
          <img src="KOH_EVENT_LOGO_2026.png" alt="King of the Hammers 2026" class="w-full h-auto drop-shadow-[0_20px_40px_rgba(0,0,0,0.8)]">
        </div>
        <p class="font-primary text-sm font-bold tracking-[0.2em] text-text-accent max-md:text-xs uppercase flex flex-col md:flex-row items-center md:items-start gap-1">Johnson Valley, CA <span class="text-primary hidden md:inline">•</span><span> Jan 31 – Feb 9, 2026</span></p>
      </div>

      <!-- Live CTAs -->
      <div class="flex flex-col z-10 relative items-center w-full md:w-2/5 md:mt-24">
        <h3 class="font-primary text-4xl text-pretty font-semibold bg-clip-text mb-6 text-transparent max-lg:text-2xl max-md:order-last max-md:mt-4 max-md:mb-0 bg-[linear-gradient(var(--gradient-text))]">Experience KOH like never before with realtime updates and live tracking.</h3>
        <div class="relative flex md:flex-col lg:flex-row w-full gap-4 max-md:gap-2.5">
          <a href="#live-feeds" class="live-cta w-full group border border-border-primary rounded-lg overflow-clip cursor-pointer transition-all duration-300 no-underline flex flex-col items-stretch hover:border-primary">
            <div class="flex-1 flex flex-col md:flex-row items-center justify-center gap-4 px-6 py-5 max-md:px-4 max-md:py-3">
              <MonitorPlay class="w-9 h-9 stroke-primary stroke-[1.5] group-hover:drop-shadow-[0_0_8px_rgba(242,181,0,0.5)] max-md:w-7 max-md:h-7" />
              <span class="font-primary text-base text-center md:text-left font-semibold tracking-widest uppercase text-text max-md:text-[0.7rem]">Live Feeds</span>
            </div>
            <div class="flex items-center justify-center gap-1.5 order-first text-sm font-bold tracking-widest text-secondary bg-background-dark py-2 px-4 max-md:px-3 max-md:text-[0.65rem]">
              <span class="w-3 h-3 bg-secondary rounded-full animate-pulse max-md:w-2 max-md:h-2"></span>
              LIVE
            </div>
          </a>
          <a href="#live-feeds" class="live-cta w-full group border border-border-primary rounded-lg overflow-clip cursor-pointer transition-all duration-300 no-underline flex flex-col items-stretch hover:border-primary">
            <div class="flex-1 flex flex-col md:flex-row items-center justify-center gap-4 px-6 py-5 max-md:px-4 max-md:py-3">
              <MapPin class="w-9 h-9 stroke-primary stroke-[1.5] group-hover:drop-shadow-[0_0_8px_rgba(242,181,0,0.5)] max-md:w-7 max-md:h-7" />
              <span class="font-primary text-base text-center md:text-left font-semibold tracking-widest uppercase text-text max-md:text-[0.7rem]">Live Maps</span>
            </div>
            <div class="flex items-center justify-center gap-1.5 order-first text-sm font-bold tracking-widest text-secondary bg-background-dark py-2 px-4 max-md:px-3 max-md:text-[0.65rem]">
              <span class="w-3 h-3 bg-secondary rounded-full animate-pulse max-md:w-2 max-md:h-2"></span>
              LIVE
            </div>
          </a>

        </div>
        <div class="relative w-full z-10 grid grid-cols-3 md:grid-cols-1 lg:grid-cols-3 gap-4 place-items-stretch mt-auto pt-4 max-md:gap-2.5">
          <a href="#drivers" class="bg-surface whitespace-nowrap rounded-sm border border-border-subtle px-4 py-3 text-center font-primary text-sm font-medium tracking-widest uppercase text-text-subtle no-underline transition-all duration-300 hover:border-primary hover:text-primary max-md:px-2 max-md:py-2.5 max-md:text-[0.65rem]">Drivers</a>
          <a href="#event-map" class="bg-surface whitespace-nowrap rounded-sm border border-border-subtle px-4 py-3 text-center font-primary text-sm font-medium tracking-widest uppercase text-text-subtle no-underline transition-all duration-300 hover:border-primary hover:text-primary max-md:px-2 max-md:py-2.5 max-md:text-[0.65rem]">Event Map</a>
          <a href="#videos" class="bg-surface whitespace-nowrap rounded-sm border border-border-subtle px-4 py-3 text-center font-primary text-sm font-medium tracking-widest uppercase text-text-subtle no-underline transition-all duration-300 hover:border-primary hover:text-primary max-md:px-2 max-md:py-2.5 max-md:text-[0.65rem]">Videos</a>
        </div>
      </div>
    </div>

  </main>

</div>

<a href="#alert" class="fixed bottom-0 left-4 right-4 md:right-auto z-50 rounded-t flex items-center justify-center gap-3 bg-linear-to-br from-secondary/90 to-secondary-dark border border-b-0 border-secondary text-white px-6 py-4 font-primary font-semibold tracking-widest uppercase cursor-pointer transition-all duration-300 no-underline hover:bg-secondary hover:shadow-[0_0_30px_rgba(214,47,5,0.4)] max-md:px-4 max-md:py-3 max-md:text-sm max-md:gap-2">
  <TriangleAlert class="w-6 h-6 shrink-0 max-md:w-[18px] max-md:h-[18px]" />
  Alert Security / Police
</a>

<style>
  :global(html), :global(body) {
    height: 100%;
    overflow-x: hidden;
    margin: 0;
    padding: 0;
  }

  :global(body) {
    font-family: var(--font-family-primary);
    background: var(--color-background-darker);
    color: var(--color-text);
    display: flex;
    flex-direction: column;
  }

  .live-cta {
    background: linear-gradient(135deg, var(--color-surface-dark) 0%, var(--color-surface) 50%, var(--color-surface-light) 100%);
    background-size: 200% 200%;
    background-position: 0% 50%;
    transition: background-position 0.5s ease, border-color 0.3s ease;
  }

  .live-cta:hover {
    background-position: 100% 50%;
  }
</style>
