<template>
  <div>
    <q-banner inline-actions style="min-height: 0;" class="bg-primary text-white dense no-margin q-py-none q-px-xs" >
      <div class="text-h6">Nodes View</div>
      <template v-slot:action>
        View Mode
        <q-btn class="q-mx-xs q-my-none" size="sm" color="info" :label=store.state.nodes_view_mode  no-caps
            @click="clickViewMode()" />
        <q-btn class="q-mx-xs q-my-none" size="sm" color="info" label="INFO"  no-caps
            @click="clickInfo()" />
        &nbsp;
        <q-input class="input-box" bg-color="grey-3" style="width: 100px;" filled dense borderless debounce="300" v-model="filter" placeholder="Search">
            <q-icon size="sm" name="search"/>
        </q-input>
        &nbsp;
        <q-btn class="q-mx-xs q-my-none" color="blue" size="sm" label="Advanced"
          @click="clickNodesViewAdvanced()"/>
        <q-btn class="q-mx-xs q-my-none" color="blue" size="sm" label="Refresh" @click="clickRefresh()"/>
        <q-btn square unelevated color="primary" icon="settings">
          <q-menu auto-close>
            <q-list style="min-width: 100px">
              <q-item>
                  <q-checkbox class="no-margin no-padding" v-model="store.state.layout.settings.NodesView.enableBackupStatus" @click="click_enableBackupStatus" label="show backups column"></q-checkbox>
              </q-item>
              <q-item>
                  <q-checkbox class="no-margin no-padding" v-model="store.state.layout.settings.NodesView.enableCANID" @click="click_enableCANID" label="show CANID column"></q-checkbox>
              </q-item>
              <q-item>
                  <q-checkbox class="no-margin no-padding" v-model="store.state.layout.settings.NodesView.enableGroup" @click="click_enableGroup" label="show Group column"></q-checkbox>
              </q-item>
              <q-item>
                  <q-checkbox class="no-margin no-padding" v-model="store.state.layout.settings.NodesView.enableSpaceLeft" @click="click_enableSpaceLeft" label="show remaining event space column"></q-checkbox>
              </q-item>
              <q-item>
                  <q-checkbox class="no-margin no-padding" v-model="store.state.layout.settings.NodesView.enableStoredEvents" @click="click_enableStoredEvents" label="show stored events column"></q-checkbox>
              </q-item>
            </q-list>
          </q-menu>
        </q-btn>
      </template>
    </q-banner>

    <div>
        <q-table
        :class=tableStyle
        bordered
        dense
        :rows=rows
        :columns="columns"
        :filter="filter"
        row-key="nodeNumber"
        virtual-scroll
        :rows-per-page-options="[0]"
        :virtual-scroll-sticky-size-start="0"
        :visible-columns="visibleColumns"
        hide-bottom
        :table-row-style-fn="rowStyleFn"
      >
      <template v-slot:body="props" >
          <q-tr :props="props" :class="(selected_nodeNumber==props.row.nodeNumber?'bg-blue-1':'bg-white') "
            class="'q-my-none' 'q-py-none'">
          <q-td key="nodeNumber" :props="props">{{ props.row.nodeNumber }}</q-td>
          <q-td key="CANID" :props="props">{{ props.row.CANID }} </q-td>
          <q-td key="nodeName" :props="props">{{ props.row.nodeName }} </q-td>
          <q-td key="group" :props="props">{{ props.row.group }} </q-td>
          <q-td key="moduleName" :props="props">{{ props.row.moduleName }}</q-td>
          <q-td key="moduleVersion" :props="props">{{ props.row.moduleVersion }}</q-td>
          <q-td key="mode" :props="props">
            <q-chip dense color="white" text-color="blue" v-if="(props.row.mode=='FLiM')">{{ props.row.mode }}</q-chip>
            <q-chip dense color="white" text-color="red" v-else>{{ props.row.mode }}</q-chip>
          </q-td>
          <q-td key="status" :props="props">
            <q-chip dense color="white" text-color="green" v-if="props.row.status">OK</q-chip>
            <q-chip dense color="white" text-color="red" v-else>OFFLINE</q-chip>
          </q-td>
          <q-td key="events" :props="props">{{ props.row.events }}</q-td>
          <q-td key="spaceLeft" :props="props">{{ props.row.spaceLeft }}</q-td>
          <q-td key="backupStatus" :props="props">
            <q-chip v-if="(props.row.backup=='OK')" dense :color=props.row.backupColour>
              {{props.row.backup}}</q-chip>
            <q-chip v-else-if="(props.row.backup=='Backup')" dense clickable :color=props.row.backupColour @click="clickBackup(props.row.nodeNumber)">
              {{props.row.backup}}</q-chip>
          </q-td>
          <q-td key="actions">
            <q-btn dense class="q-mx-xs q-my-none" color="light-blue-2" text-color="black" size="md" label="Events"
              @click="clickEvents(props.row.nodeNumber)" no-caps/>
            <q-btn dense class="q-mx-xs q-my-none" outline color="primary" size="md" label="Name"
              @click="clickNameNode(props.row.nodeNumber)" no-caps/>
            <q-btn dense class="q-mx-xs q-my-none" outline color="primary" size="md" label="Parameters"
              @click="clickParameters(props.row.nodeNumber)" no-caps/>
            <q-btn dense class="q-mx-xs q-my-none" outline color="primary" size="md" label="Variables"
              @click="clickVariables(props.row.nodeNumber)" no-caps/>
            <q-btn dense class="q-mx-xs q-my-none" outline v-if="(!props.row.vlcb)" disabled color="primary" size="md" label="CBUS"
              @click="clickVLCB(props.row.nodeNumber)" no-caps/>
            <q-btn dense class="q-mx-xs q-my-none" outline v-if="(props.row.vlcb)" color="primary" size="md" label="VLCB"
              :disabled="!props.row.status" @click="clickVLCB(props.row.nodeNumber)" no-caps/>
            <q-btn dense class="q-mx-xs q-my-none" color="blue-grey-1" text-color="blue-grey-14" size="md" label="Advanced"
              @click="clickNodeAdvanced(props.row.nodeNumber)" no-caps/>
            <q-btn dense class="q-mx-xs q-my-none" outline color="negative" size="md" label="Delete"
              @click="clickDeleteNode(props.row.nodeNumber)" no-caps/>

              </q-td>
            </q-tr>
          </template>
        </q-table>
      </div>

      <advancedNodeDialog v-model='showAdvancedNodeDialog'
        :nodeNumber = selectedNode
      />

      <div style="height:35vh;">
      <EventsListByNode v-if="((selected_node_valid == true) && (store.state.nodes_view_mode=='Split'))"
        :nodeNumber = store.state.selected_node
      />
      </div>

      <nameNodeDialog v-model='showNameNodeDialog'
        :nodeNumber = store.state.selected_node
      />

      <NodeBackupDialog v-model='showNodeBackupDialog'
        :nodeNumber = selected_nodeNumber
      />

      <nodeEventsDialog v-model='showNodeEventsDialog'
        :nodeNumber = store.state.selected_node
      />

      <nodeParametersDialog v-model='showNodeParametersDialog'
        :nodeNumber = store.state.selected_node
      />

      <nodeVariablesDialog v-model='showNodeVariablesDialog'
        :nodeNumber = selected_nodeNumber
      />

      <NodesViewAdvancedDialog v-model='showNodesViewAdvancedDialog'/>

      <NodesViewInfoDialog v-model='showNodesViewInfoDialog'/>

      <WaitingOnBusTrafficDialog v-model='showWaitingOnBusTrafficDialog'
      callingModule = "Nodes View"
      :message = WaitingOnBusTrafficMessage
      @WaitingOnBusTrafficDialogEvent="WaitingOnBusTrafficDialogReturn = $event"
      />

      <vlcbServicesDialog  v-model='showVLCBServicesDialog'
        :nodeNumber = store.state.selected_node
      />

      <iFrameDialog v-model='showiFrameDialog'
        :URL=exampleURL />

  </div>
</template>

<script setup>
import {inject, ref, onBeforeMount, onMounted, computed, watch} from "vue"
import { date, useQuasar, scroll } from 'quasar'
import * as utils from "components/functions/utils.js"
import * as eventFunctions from "components/functions/EventFunctions.js"
import cbusLib from "cbuslibrary"
import {NodeParametersLoaded} from "components/functions/NodeFunctions.js"
import EventsListByNode from "components/views/EventsListByNode"
import advancedNodeDialog from "components/dialogs/advancedNodeDialog"
import nameNodeDialog from "components/dialogs/NameNodeDialog"
import nodeEventsDialog from "components/dialogs/nodeEventsDialog"
import nodeParametersDialog from "components/dialogs/NodeParametersDialog"
import nodeVariablesDialog from "components/dialogs/NodeVariablesDialog"
import NodesViewAdvancedDialog from "components/dialogs/NodesViewAdvancedDialog"
import NodesViewInfoDialog from "components/dialogs/NodesViewInfoDialog"
import vlcbServicesDialog from "components/dialogs/VLCBServicesDialog"
import iFrameDialog from "components/dialogs/iFrameDialog";
import WaitingOnBusTrafficDialog from "components/dialogs/WaitingOnBusTrafficDialog";
import NodeBackupDialog from "components/dialogs/NodeBackupDialog"


const $q = useQuasar()

const visibleColumns = ref([])

const columns = [
  {name: 'nodeNumber', field: 'nodeNumber', required: true, label: 'Node', align: 'center', sortable: true},
  {name: 'CANID', field: 'CANID', label: 'CAN ID', align: 'center', sortable: true},
  {name: 'nodeName', field: 'nodeName', required: true, label: 'Name', align: 'left', sortable: true},
  {name: 'group', field: 'group', label: 'Group', align: 'left', sortable: true},
  {name: 'moduleName', field: 'moduleName', required: true, label: 'Module', align: 'left', sortable: true},
  {name: 'moduleVersion', field: 'moduleVersion', required: true, label: 'Version', align: 'left', sortable: true},
  {name: 'mode', field: 'mode', required: true, label: 'Mode', align: 'left', sortable: true},
  {name: 'status', field: 'status', required: true, label: 'Status', align: 'left', sortable: true},
  {name: 'events', field: 'events', label: 'Stored Events', align: 'center', sortable: true},
  {name: 'spaceLeft', field: 'spaceLeft', label: 'Space', align: 'center', sortable: true},
  {name: 'backupStatus', field: 'backupStatus', label: 'Backup', align: 'left', sortable: true},
  {name: 'actions', field: 'actions', required: true, label: 'Actions', align: 'left', sortable: false}
]

const store = inject('store')
const logPrefix = "NodesView"
const filter = ref('')
const rows = ref([])
const selectedNode = ref()
const selected_node_valid = ref(false)
const showAdvancedNodeDialog = ref(false)
const showNodesViewAdvancedDialog = ref(false)
const showNameNodeDialog = ref(false)
const showNodeEventsDialog = ref(false)
const showNodeParametersDialog = ref(false)
const showNodesViewInfoDialog = ref(false)
const showNodeVariablesDialog = ref(false)
const selected_nodeNumber = ref()
const showVLCBServicesDialog = ref(false)
const showWaitingOnBusTrafficDialog = ref(false)
const showiFrameDialog = ref(false)
const exampleURL = ref("dummyModule/index.html")
const WaitingOnBusTrafficMessage = ref('')
const WaitingOnBusTrafficDialogReturn = ref('')
const tableStyle = ref("nodes-view-split-table")
const showNodeBackupDialog = ref(false)

const nodesUpdated = computed(() => {
  return store.state.nodes.updateTimestamp
})

//
//
watch(nodesUpdated, () => {
  //utils.timeStampedLog(logPrefix + `: WATCH: nodesUpdated ` + nodesUpdated.value)
  update_rows()
})

//
//
const layoutUpdated = computed(() => {
  return store.state.layout.updateTimestamp
})

//
//
watch(layoutUpdated, () => {
  //utils.timeStampedLog(logPrefix + `: WATCH: layoutUpdated`)
  update_rows()
})

//
//
const update_rows = () => {
//  utils.timeStampedLog(logPrefix + ': update_rows')
  rows.value = []
  let nodeList = Object.values(store.state.nodes)
  nodeList.forEach(node => {
    // don't show node number 0
    if (node.nodeNumber > 0){
      let output = {}
      output['nodeNumber'] = parseInt(node.nodeNumber)
      output['CANID'] = node.CANID
      output['nodeName'] = store.getters.node_name(node.nodeNumber)
      output['group'] = store.getters.node_group(node.nodeNumber)
      output['moduleName'] = store.getters.module_name(node.nodeNumber)
      output['moduleVersion'] = store.getters.module_version(node.nodeNumber)
      output['component'] = node.component
      output['status'] = node.status
      if (store.getters.node_backup_required(node.nodeNumber) == true){
        output['backupColour'] = 'red-3'
        output['backup'] = "Backup"
      } else if (backupCount(node.nodeNumber) > 0 ){
        output['backupColour'] = 'green-3'
        output['backup'] = "OK"
      } else {
        output['backupColour'] = 'red-3'
        output['backup'] = "Backup"
      }
      if (node.flim == true) {
        output['mode'] = 'FLiM'
      } else if (node.flim == false) {
        output['mode'] = 'SLiM'
        output['backup'] = ""               // don't show if SLiM
      } else {
        output['mode'] = 'unknown'
        output['backup'] = ""               // don't show if unknown
      }
      output['events'] = node.eventCount
      output['spaceLeft'] = node.eventSpaceLeft
      output['vlcb'] = node.VLCB
      rows.value.push(output)
      //utils.timeStampedLog(logPrefix + `: update_rows: ${JSON.stringify(output)}`)
    }
  })
}

const rowStyleFn = (row) =>{
  //utils.timeStampedLog(logPrefix + `: rowStyleFn: ${JSON.stringify(row.nodeNumber)}`)
  let nodeNumber = row.nodeNumber
  if (nodeNumber in store.state.layout.nodeDetails) {
    return 'color:' + store.state.layout.nodeDetails[nodeNumber].colour
  } else {
    return 'color:black'
  }
}

//
//
const backupCount = (nodeNumber) => {
  try {
    let node = store.state.layout.nodeDetails[nodeNumber]
    return (node.backupList != undefined) ? node.backupList.length : 0
  } catch (err){
    return 0
  }
}

//
//
onBeforeMount(() => {
  //utils.timeStampedLog(logPrefix + `: onBeforeMount`)
  getSettings()
  if (store.state.nodes_view_mode == undefined){
    store.state.nodes_view_mode = 'Split'
  }
  if (store.state.nodes_view_mode == 'Split'){
    tableStyle.value = "nodes-view-split-table"
  } else {
    tableStyle.value = "nodes-view-full-table"
  }
 update_rows()
})

//
//
const getSettings = () => {
  //utils.timeStampedLog(logPrefix + `: getSettings:`)
  if (store.state.layout.settings == undefined){store.state.layout["settings"] = {"NodesView":{}}}
  if (store.state.layout.settings.NodesView == undefined){store.state.layout.settings["NodesView"] = {}}
  //
  if (store.state.layout.settings.NodesView.enableBackupStatus == undefined){
    store.state.layout.settings.NodesView['enableBackupStatus'] = true
    store.state.update_layout_needed = true
  }
  //
  if (store.state.layout.settings.NodesView.enableCANID == undefined){
    store.state.layout.settings.NodesView['enableCANID'] = true
    store.state.update_layout_needed = true
  }
  //
  if (store.state.layout.settings.NodesView.enableGroup == undefined){
    store.state.layout.settings.NodesView['enableGroup'] = true
    store.state.update_layout_needed = true
  }
  if (store.state.layout.settings.NodesView.enableSpaceLeft == undefined){
    store.state.layout.settings.NodesView['enableSpaceLeft'] = true
    store.state.update_layout_needed = true
  }
  if (store.state.layout.settings.NodesView.enableStoredEvents == undefined){
    store.state.layout.settings.NodesView['enableStoredEvents'] = true
    store.state.update_layout_needed = true
  }
  utils.setVisibleColumn(visibleColumns.value, "backupStatus", store.state.layout.settings.NodesView.enableBackupStatus)
  utils.setVisibleColumn(visibleColumns.value, "CANID", store.state.layout.settings.NodesView.enableCANID)
  utils.setVisibleColumn(visibleColumns.value, "group", store.state.layout.settings.NodesView.enableGroup)
  utils.setVisibleColumn(visibleColumns.value, "spaceLeft", store.state.layout.settings.NodesView.enableSpaceLeft)
  utils.setVisibleColumn(visibleColumns.value, "events", store.state.layout.settings.NodesView.enableStoredEvents)
}

//
//
const select_node_row = async (nodeNumber) => {
  //utils.timeStampedLog(logPrefix + ': select_node_row: node ' + nodeNumber)
  store.state.selected_node = nodeNumber
  selected_nodeNumber.value = nodeNumber    // used to highlight row
  selected_node_valid.value = true
  // give the module chance to report it's events
  await utils.sleep(300)
//    utils.timeStampedLog(logPrefix + ': node row ', store.state.selected_node + " selected")
}

//
//
store.eventBus.on('NODE_DELETED_EVENT', (nodeNumber) => {
//  utils.timeStampedLog(logPrefix + ': NODE_DELETED_EVENT - node number ' + nodeNumber)
  if (store.state.selected_node == nodeNumber){
    selected_node_valid.value = false
  }
})

//
//
store.eventBus.on('LIST_OF_BACKUPS_FOR_ALL_NODES', () => {
//  utils.timeStampedLog(logPrefix + ': LIST_OF_BACKUPS_FOR_ALL_NODES')
  update_rows()
})

//
//
store.eventBus.on('LAYOUT_DATA', () => {
//  utils.timeStampedLog(logPrefix + ': LAYOUT_DATA')
  getSettings()
})

//
//
const checkNodeParameters = async (nodeNumber) => {
  //utils.timeStampedLog(logPrefix + ': checkNodeParameters: node ' + nodeNumber)
  //
  // check if parameters have already been fully retrieved
  if(NodeParametersLoaded(store, nodeNumber)){
    // parameters exist, so don't need to load
  } else {
    WaitingOnBusTrafficDialogReturn.value =''
    WaitingOnBusTrafficMessage.value = "Loading Node Parameters"
    showWaitingOnBusTrafficDialog.value = true
    store.methods.request_all_node_parameters(nodeNumber, 20, 100)
    // allow up to 2 minutes to finish loading
    let startTime = Date.now()
    while ((Date.now() - startTime) < 120000){
      if (WaitingOnBusTrafficDialogReturn.value.length > 0)
      {
        // success if we exit early
        utils.timeStampedLog(logPrefix + `: checkNodeParameters: early exit ${Date.now() - startTime} `)
        break
      }
      await utils.sleep (100)
    }
    showWaitingOnBusTrafficDialog.value = false
    utils.timeStampedLog(logPrefix + `: checkNodeParameters: WaitingOnBusTraffic ended`)
  }
  let result = NodeParametersLoaded(store, nodeNumber)
  if ( result == false){
    utils.timeStampedLog(logPrefix + `: checkNodeParameters: node ${nodeNumber} failed`)
    $q.notify({
      message: 'Reading Node Parameters has failed',
      caption: 'please check connections to node',
      timeout: 5000,
      type: 'warning',
      position: 'center',
      actions: [ { label: 'Dismiss' } ]
    })
  }
  return result
}

//
// raise notification if nodeDescriptor file not present
const checkFileLoad = async (nodeNumber) => {
//  await utils.sleep(500)
  //utils.timeStampedLog(logPrefix + `: checkFileLoad`)
  if (store.state.loadFile_notification_raised[nodeNumber] == undefined) {
    if (store.state.nodeDescriptors[nodeNumber] == undefined)
    {
      $q.notify({
        message: 'NPD: Failed to load descriptor file for module identifier ' + store.state.nodes[nodeNumber].moduleIdentifier,
        timeout: 0,
        type: 'warning',
        position: 'center',
        actions: [ { label: 'Dismiss' } ]
      })
      store.state.loadFile_notification_raised[nodeNumber]=true;
    }
  }
}

//
//
const checkNodeVariables = async (nodeNumber) => {
  //utils.timeStampedLog(logPrefix + ': checkNodeVariables: node ' + nodeNumber)
  var maxNodeVariableIndex = store.state.nodes[nodeNumber].parameters[6]
  if(store.state.nodes[nodeNumber].nodeVariables[maxNodeVariableIndex] != undefined){
    //utils.timeStampedLog(logPrefix + ": checkNodeVariables: already read")
  } else {
    WaitingOnBusTrafficDialogReturn.value =''
    WaitingOnBusTrafficMessage.value = "Loading Node Variables"
    store.methods.request_all_node_variables(nodeNumber)
    showWaitingOnBusTrafficDialog.value = true
    // wait for variables to load
    for (let i = 0; i < 10000; i++){
      if (WaitingOnBusTrafficDialogReturn.value.length > 0) break
      await utils.sleep (10)
    }
    showWaitingOnBusTrafficDialog.value = false
  }
}

/*/////////////////////////////////////////////////////////////////////////////

Click event handlers

/////////////////////////////////////////////////////////////////////////////*/

//
//
const clickBackup = async (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: clickBackup ` + nodeNumber)
  if (store.state.nodes[nodeNumber].status){
    selected_nodeNumber.value=nodeNumber
    await checkNodeParameters(nodeNumber)
    // check if parameters have been fully retrieved
    if(NodeParametersLoaded(store, nodeNumber)){
      showNodeBackupDialog.value=true
    }
  } else {
    const result = $q.notify({
      message: `node is offline`,
      timeout: 0,
      position: 'center',
      color: 'info',
      actions: [
        { label: 'dismiss' }
      ]
    })
  }
}

//
//
const clickDeleteNode = (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: clickDeleteNode ` + nodeNumber)
  const result = $q.notify({
    message: 'Are you sure you want to delete node '+ store.getters.node_name(nodeNumber),
    timeout: 0,
    position: 'center',
    color: 'primary',
    actions: [
      { label: 'YES', color: 'white', handler: async () => {
        store.methods.remove_node(nodeNumber)
        store.eventBus.emit('NODE_DELETED_EVENT', nodeNumber)
      } },
      { label: 'NO', color: 'white', handler: () => { /* ... */ } }
    ]
  })
}

//
//
const click_enableBackupStatus = (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: click_enableBackupStatus ${store.state.layout.settings.NodesView.enableBackupStatus}`)
  utils.setVisibleColumn(visibleColumns.value, "backupStatus", store.state.layout.settings.NodesView.enableBackupStatus)
  store.state.update_layout_needed = true
}

//
//
const click_enableCANID = (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: click_enableCANID ${store.state.layout.settings.NodesView.enableCANID}`)
  utils.setVisibleColumn(visibleColumns.value, "CANID", store.state.layout.settings.NodesView.enableCANID)
  store.state.update_layout_needed = true
}

//
//
const click_enableGroup = (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: click_enableGroup ${store.state.layout.settings.NodesView.enableGroup}`)
  utils.setVisibleColumn(visibleColumns.value, "CANID", store.state.layout.settings.NodesView.enableGroup)
  store.state.update_layout_needed = true
}

//
//
const click_enableSpaceLeft = (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: click_enableSPACE ${store.state.layout.settings.NodesView.enableSpaceLeft}`)
  utils.setVisibleColumn(visibleColumns.value, "spaceLeft", store.state.layout.settings.NodesView.enableSpaceLeft)
  store.state.update_layout_needed = true
}

//
//
const click_enableStoredEvents = (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: click_enableStoredEvents ${store.state.layout.settings.NodesView.enableStoredEvents}`)
  utils.setVisibleColumn(visibleColumns.value, "events", store.state.layout.settings.NodesView.enableStoredEvents)
  store.state.update_layout_needed = true
}

//
//
const clickEvents = async (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: clickEvents: node ` + nodeNumber)

  // re-assert FCU compatibility on or off
  try {
    let ModeNumber = 0x11   // Turn off FCU compatibility
    if (store.state.layout.connectionDetails.FCU_Compatibility == true){
        ModeNumber = 0x10   // Turn on FCU compatibility
    }
    let commandString = cbusLib.encodeMODE(0, ModeNumber)
    store.methods.send_cbus_message(commandString)
  } catch (err){
    console.log(name + `: backupNode ${err}`)
  }

  selected_nodeNumber.value = nodeNumber    // used to highlight row
  await checkNodeParameters(nodeNumber)
  // check if parameters have been fully retrieved
  if(NodeParametersLoaded(store, nodeNumber)){
    await checkNodeVariables(nodeNumber)
    eventFunctions.requestAllNodeEvents(store, nodeNumber)
    await select_node_row(nodeNumber)
    if (store.state.nodes_view_mode == 'Full'){
      showNodeEventsDialog.value = true
    }
  }
}

//
//
const clickViewMode = () => {
  utils.timeStampedLog(logPrefix + `: clickViewMode ${store.state.nodes_view_mode}`)
  store.state.nodes_view_mode = (store.state.nodes_view_mode == 'Full') ? 'Split' : 'Full'
  if (store.state.nodes_view_mode == 'Split'){
    tableStyle.value = "nodes-view-split-table"
  } else {
    tableStyle.value = "nodes-view-full-table"
  }
  selected_node_valid.value = false
}

//
//
const clickInfo = () => {
  utils.timeStampedLog(logPrefix + `: clickInfo`)
  showNodesViewInfoDialog.value = true
}

//
//
const clickNameNode = async (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: clickNameNode: node ` + nodeNumber)
  selected_nodeNumber.value = nodeNumber    // used to highlight row
  await select_node_row(nodeNumber)
  showNameNodeDialog.value = true;
}

//
//
const clickNodeAdvanced = async (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: clickNodeAdvanced`)
  selected_nodeNumber.value = nodeNumber    // used to highlight row
  await checkNodeParameters(nodeNumber)
  // check if parameters have been fully retrieved
  if(NodeParametersLoaded(store, nodeNumber)){
    await select_node_row(nodeNumber)
    selectedNode.value = nodeNumber
    showAdvancedNodeDialog.value=true
    utils.timeStampedLog(logPrefix + ': clickAdvanced: node' + store.state.selected_node)
  }
}

//
//
const clickNodesViewAdvanced = async () => {
  utils.timeStampedLog(logPrefix + `: clickNodesViewAdvanced:`)
  showNodesViewAdvancedDialog.value = true
}

//
//
const clickParameters = async (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: clickParameters`)
  selected_nodeNumber.value = nodeNumber    // used to highlight row
  // clear out parameters to force them to be reloaded
  store.state.nodes[nodeNumber].parameters = {}
  if (await checkNodeParameters(nodeNumber)){
    //utils.timeStampedLog(logPrefix + `: clickParameters: checkNodeParameters true`)
    await select_node_row(nodeNumber)
    //utils.timeStampedLog(logPrefix + `: clickParameters: node ` + nodeNumber)
    showNodeParametersDialog.value = true
  }
}

//
//
const clickRefresh = () => {
  utils.timeStampedLog(logPrefix + ': clickRefresh')
  store.methods.query_all_nodes()
}

//
//
const clickVariables = async (nodeNumber) => {
  utils.timeStampedLog(logPrefix + `: clickVariables: node ` + nodeNumber)
  // re-assert FCU compatibility on or off
  try {
    let ModeNumber = 0x11   // Turn off FCU compatibility
    if (store.state.layout.connectionDetails.FCU_Compatibility == true){
        ModeNumber = 0x10   // Turn on FCU compatibility
    }
    let commandString = cbusLib.encodeMODE(0, ModeNumber)
    store.methods.send_cbus_message(commandString)
  } catch (err){
    console.log(name + `: backupNode ${err}`)
  }
  selected_nodeNumber.value = nodeNumber    // used to highlight row
  await checkNodeParameters(nodeNumber)
  // check if parameters have been fully retrieved
  if(NodeParametersLoaded(store, nodeNumber)){
    await select_node_row(nodeNumber)
    if ((nodeNumber == 1000) && store.getters.develop()){
      showiFrameDialog.value = true
    } else {
      await checkNodeVariables(nodeNumber)
      showNodeVariablesDialog.value = true
    }
  }
}

//
//
const clickVLCB = async (nodeNumber) => {
  utils.timeStampedLog(logPrefix + ': clickVLCB')
  selected_nodeNumber.value = nodeNumber    // used to highlight row
  await checkNodeParameters(nodeNumber)
  await select_node_row(nodeNumber)
  await store.methods.request_service_discovery(store.state.selected_node)
  // give the module chance to report it's services before we request diagnostics
  await utils.sleep(200)
  showVLCBServicesDialog.value = true
}


</script>

<style lang="sass">
.nodes-view-full-table
  /* height or max-height is important */
  height: 89vh

  .q-table__top,
  .q-table__bottom,
  thead tr:first-child th
    /* bg color is important for th; just specify one */
    /* otherwise you see the table scrolling underneath the header */
    background-color: $blue-grey-1

  thead tr th
    position: sticky
    z-index: 1
  thead tr:first-child th
    top: 0

  /* this is when the loading indicator appears */
  &.q-table--loading thead tr:last-child th
    /* height of all previous header rows */
    top: 48px

  /* prevent scrolling behind sticky top row on focus */
  tbody
    /* height of all previous header rows */
    scroll-margin-top: 48px

.nodes-view-split-table
  /* height or max-height is important */
  height: 42vh

  .q-table__top,
  .q-table__bottom,
  thead tr:first-child th
    /* bg color is important for th; just specify one */
    /* otherwise you see the table scrolling underneath the header */
    background-color: $blue-grey-1

  thead tr th
    position: sticky
    z-index: 1
  thead tr:first-child th
    top: 0

  /* this is when the loading indicator appears */
  &.q-table--loading thead tr:last-child th
    /* height of all previous header rows */
    top: 48px

  /* prevent scrolling behind sticky top row on focus */
  tbody
    /* height of all previous header rows */
    scroll-margin-top: 48px

  </style>

<style scoped>
:deep(.input-box .q-field__control),
:deep(.input-box .q-field__marginal) {
  height: 25px;
  font-size: 12px;
}
</style>
