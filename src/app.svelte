<script lang="ts">
import './app.css'
import { route, Router, type RouteConfig } from '@mateothegreat/svelte5-router'
import Home from './routes/home.svelte'
import Kitchen from './routes/kitchen.svelte'

const routes: RouteConfig[] = [
	{ path: '/', component: Home },
	{ path: '/kitchen', component: Kitchen }
]
</script>

<main class="m-auto flex w-full max-w-lg gap-4 p-4 shadow">
	<nav class="flex gap-2">
		<a
			use:route
			href="/">
			Home
		</a>
		|
		<a
			use:route
			href="/kitchen">
			Kitchen
		</a>
	</nav>
	<span class="flex-1"></span>
	<Router routes={routes} />
</main>
