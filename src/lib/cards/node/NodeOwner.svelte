<script lang="ts">
	import CardListEntry from '../CardListEntry.svelte';
	import type { Node } from '$lib/common/types';
	import OnlineUserIndicator from '$lib/parts/OnlineUserIndicator.svelte';
	import { changeNodeOwner } from '$lib/common/api';
	import { openDrawer, toastError, toastSuccess } from '$lib/common/funcs';
	import { debug } from '$lib/common/debug';
	import { getDrawerStore, getToastStore } from '@skeletonlabs/skeleton';
	import { slide } from 'svelte/transition';

	import RawMdiSwapHorizontal from '~icons/mdi/swap-horizontal';
	import RawMdiCheckCircleOutline from '~icons/mdi/check-circle-outline';
	import RawMdiCloseCircleOutline from '~icons/mdi/close-circle-outline';

	import { App } from '$lib/States.svelte';

	type NodeOwnerProps = {
		node: Node,
	}
	let { node }: NodeOwnerProps = $props()
	
	const drawerStore = getDrawerStore();

</script>

<CardListEntry title="Owner:" top>
	<div class="flex flex-row items-center gap-3 justify-end">
		<!--button type="button" class="btn-sm ml-0"-->
		<a
			href=" "
			onclick={() => {
				openDrawer(drawerStore, 'userDrawer-' + node.user.id, node.user);
			}}
		>
			{node.user.name}
		</a>
		<!--/button-->
		<OnlineUserIndicator user={node.user} />
	</div>
</CardListEntry>
