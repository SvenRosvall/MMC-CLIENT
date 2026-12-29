<template>

    <q-btn class="q-mx-xs q-my-none" color="blue" size="sm" label="Advanced">
      <q-menu>
        <q-list style="min-width: 220px">
        <q-item clickable v-close-popup @click="clickDeleteAllOffline()">
          <q-item-section>Delete Offline Nodes</q-item-section>
          <q-tooltip anchor="center left" self="center right" max-width="300px">
            This will remove all nodes in the list with a status of 'Offline'<br>
            Offline means any node that hasn't communicated since MMC started this time
          </q-tooltip>
        </q-item>

        <q-item clickable v-close-popup @click="clickNodeZeroParameters()">
          <q-item-section>Node 0 parameters</q-item-section>
          <q-tooltip anchor="center left" self="center right" max-width="300px">
            A node with an ID of 0 won't show in the main node view, but it's parameters can be viewed from here.<br>
            An uninitialised node will have an ID of 0, as will a SLiM consumer node, so if there is more than one node with ID 0, then the last one to respond will be displayed
          </q-tooltip>
        </q-item>

        <q-item clickable v-close-popup @click="clickProgramNode()">
          <q-item-section>Program Node in boot mode</q-item-section>
          <q-tooltip anchor="center left" self="center right" max-width="300px">
            A node in boot mode (both green &amp; yellow led on) won't respond to CBUS commands, but can be programmed from here
          </q-tooltip>
        </q-item>

        </q-list>
      </q-menu>
    </q-btn>

    <nodeParametersDialog v-model='showNodeParametersDialog'
      :nodeNumber = 0
    />

    <programNodeDialog v-model='showProgramNodeDialog'
      :nodeNumber = "0"
      mode = "BOOT"
    />

      <WaitingOnBusTrafficDialog v-model='showWaitingOnBusTrafficDialog'
        callingModule = "NodesView Advanced"
        :message = WaitingOnBusTrafficMessage
        @WaitingOnBusTrafficDialogEvent="WaitingOnBusTrafficDialogReturn = $event"
      />

</template>


<script setup>


import {inject, onBeforeMount, onMounted, ref} from "vue";
import * as utils from "components/functions/utils.js"
import nodeParametersDialog from "components/dialogs/NodeParametersDialog"
import { date, useQuasar, scroll } from 'quasar'
import {NodeParametersLoaded} from "components/functions/NodeFunctions.js"
import programNodeDialog from "components/dialogs/programNodeDialog"
import WaitingOnBusTrafficDialog from "components/dialogs/WaitingOnBusTrafficDialog";


const $q = useQuasar()

const store = inject('store')
const name = "NodesViewAdvancedMenu"
const showNodeParametersDialog = ref(false)
const showProgramNodeDialog = ref(false)
const showWaitingOnBusTrafficDialog = ref(false)
const WaitingOnBusTrafficDialogReturn = ref('')
const WaitingOnBusTrafficMessage = ref('')


//
//
const checkNodeParameters = async (nodeNumber) => {
  //utils.timeStampedLog(name + ': checkNodeParameters: node ' + nodeNumber)
  //
  // check if parameters have already been fully retrieved
  if(NodeParametersLoaded(store, nodeNumber)){
    // parameters exist, so don't need to load
  } else {
    WaitingOnBusTrafficDialogReturn.value =''
    WaitingOnBusTrafficMessage.value = "Loading Node Parameters"
    showWaitingOnBusTrafficDialog.value = true
    store.methods.request_all_node_parameters(nodeNumber, 20, 100)
    // allow up to 1 minute to finish loading
    let startTime = Date.now()
    while ((Date.now() - startTime) < 60000){
      if (WaitingOnBusTrafficDialogReturn.value.length > 0) { break }
      await utils.sleep (100)
    }
    showWaitingOnBusTrafficDialog.value = false
  }
  if (NodeParametersLoaded(store, nodeNumber) == false){
    utils.timeStampedLog(name + `: checkNodeParameters: node ${nodeNumber} failed`)
    $q.notify({
      message: 'Reading Node Parameters has failed',
      caption: 'please check connections to node',
      timeout: 5000,
      type: 'warning',
      position: 'center',
      actions: [ { label: 'Dismiss' } ]
    })
  }
  return NodeParametersLoaded(store, nodeNumber)
}

//
// deletes offline nodes one-by-one
// needs a delay between each, otherwise doesn't keep up
// a bulk delete would be quicker, but would need new WebSocket message
//
const deleteAllOfflineNodes = async () => {
  // don't use forEach, as await doesn't work
  var offLineList = []
  for(const nodeNumber in store.state.nodes){
    //utils.timeStampedLog(name + `: clickDeleteAllOffline: node ${JSON.stringify(nodeNumber, null, " ")}`)
    //utils.timeStampedLog(name + `: clickDeleteAllOffline: node ${nodeNumber}`)
    try{
      // offline is status==false
      if (store.state.nodes[nodeNumber].status != true){
        //utils.timeStampedLog(name + `: clickDeleteAllOffline: delete node ${nodeNumber}`)
        offLineList.push(nodeNumber)
        //store.eventBus.emit('NODE_DELETED_EVENT', nodeNumber)
      }
    }catch{}
  }
  utils.timeStampedLog(name + `: clickDeleteAllOffline: delete ${offLineList.length} nodes`)
  store.methods.remove_multiple_nodes(offLineList)
}

/*/////////////////////////////////////////////////////////////////////////////

Click event handlers

/////////////////////////////////////////////////////////////////////////////*/

//
//
const clickDeleteAllOffline = async () => {
  utils.timeStampedLog(name + `: clickDeleteAllOffline`)
  const result = $q.notify({
    message: 'Are you sure you want to delete all offline nodes?',
    timeout: 0,
    position: 'center',
    color: 'primary',
    actions: [
      { label: 'YES', color: 'white', handler: async () => {
        await deleteAllOfflineNodes()
      } },
      { label: 'NO', color: 'white', handler: () => { /* ... */ } }
    ]
  })
}

//
//
const clickNodeZeroParameters = async () => {
  utils.timeStampedLog(name + `: clickNodeZeroParameters`)
  // clear out parameters to force them to be reloaded
  if (store.state.nodes[0] == undefined){ store.state.nodes[0] = {} }
  store.state.nodes[0].parameters = {}
  if (await checkNodeParameters(0)){
    showNodeParametersDialog.value = true
  }
}

const clickProgramNode = () => {
  utils.timeStampedLog(name + `: clickProgramNode: BOOT mode `)
  showProgramNodeDialog.value = true
}


</script>

<style scoped>

</style>
