<script lang="ts">
    import Lenis from 'lenis'

    import { Button } from '#lib/components/ui/button/index.ts'
    import Bio from '#lib/components/Bio.svelte'
    import TechDisplay from '#lib/components/tech/TechDisplay.svelte'
    import ArrowDown from '@lucide/svelte/icons/arrow-down'
    import ProjectDisplay from '#lib/components/projects/ProjectDisplay.svelte'
    import { browser } from '$app/env'

    let index: HTMLElement | null = null
    let projects: HTMLElement | null = null
    let lenis: Lenis | null = null

    if (browser) {
        lenis = new Lenis({ autoRaf: true })
    }
</script>

<div bind:this={index} class="container flex h-screen w-screen flex-col justify-center">
    <div class="flex max-h-[70%] flex-col items-center gap-8 md:flex-row">
        <Bio />
        <TechDisplay class="ml-auto max-h-full" />
    </div>
    <Button
        variant="outline"
        size="icon"
        class="mx-auto translate-y-20 rounded-full shadow-md"
        onclick={() => lenis?.scrollTo(projects!)}
    >
        <ArrowDown />
    </Button>
</div>
<div bind:this={projects} class="container flex min-h-screen w-screen flex-col justify-center">
    <h1 class="mb-10 text-4xl font-bold tracking-tight">Projects</h1>
    <ProjectDisplay />
</div>
