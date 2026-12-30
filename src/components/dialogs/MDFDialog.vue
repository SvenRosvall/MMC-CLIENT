<template>
  <q-dialog v-model='model' persistent>
    <q-card class="q-pa-none q-ma-none" style="min-width: 1100px; min-height: 60vh;">

      <q-card-section class="q-pa-none q-ma-none">
        <q-banner inline-actions style="min-height: 0;" class="bg-primary text-white dense no-margin g-py-none">
          <div class="text-h6">
            Module Descriptor File Management
          </div>
          <template v-slot:action>
            <q-btn flat color="white" size="md" label="Close" v-close-popup="3"/>
          </template>
        </q-banner>
      </q-card-section>

      <q-card-section style="max-height: 84vh" class="scroll no-margin q-py-none">

        <!-- 1st element -->
        <q-card flat style="min-width: 950px;" class="row no-margin q-pa-none">

          <q-card-section style="width: 450px;" class="no-margin q-py-none">
            <div class="text-h6">Current node:</div>
            <div class="text-subtitle2">
              Module name: {{ store.state.nodes[nodeNumber].moduleName }}<br/>
              Module identifier: {{ store.state.nodes[nodeNumber].moduleIdentifier }}<br/>
              Module version: {{ store.state.nodes[nodeNumber].moduleVersion }}<br/>
              Firmware Processor: {{ store.state.nodes[nodeNumber].firmwareProcessorName }}<br/>
              Firmware Processor Type: {{ store.state.nodes[nodeNumber].firmwareProcessorType }}<br/>
              Physical Processor: {{ store.state.nodes[nodeNumber].cpuDeviceName }}<br/>
              Physical Processor Type: {{ store.state.nodes[nodeNumber].cpuDeviceType }}<br/>
              Current module descriptor:  {{ moduleDescriptorFilename }}<br/>
              Current descriptor location:  {{ moduleDescriptorLocation }}
            </div>
          </q-card-section>

          <q-card-section  style="width: 550px;" class="no-margin q-py-none">
            <div class="text-subtitle2">
              The file is matched using the module identifier, version number and processor type, the name portion is not used.<br/>
              If the physical processor type is not available, then the firmware processor type is used.<br/>
              If no match is found, then it will fall back to using just the module identifier and the version number.<br/>
              Modules that need files using the processor type are the exception, most won't use it.<br/>
              User files always take precedence if same filename exists in System, allowing permanent override of System files.<br/>
              User file timestamp is in red if a newer System file exists - to use the newer System file, delete the User file.<br/>
            </div>
            <q-card-actions class="text-primary">
              <q-btn color="positive" size="sm" label="Upload new file" @click="clickUpload()" />
            </q-card-actions>
          </q-card-section>

        </q-card>


        <!-- 2nd element -->
        <q-card flat style="max-height: 70vh; min-width: 950px;" class="no-margin q-pa-none">

          <q-card-section flat class="no-margin q-pa-none row">

            <q-card flat style="max-height: 49vh" class="scroll no-margin q-pa-none">
              <q-card-section class="no-margin q-pa-xs"  style="min-width: 430px;">
                <div class="text-h6">System files for this module type</div>
                <q-table
                  flat bordered
                  dense
                  :rows="systemRows"
                  :columns="systemColumns"
                  row-key="file"
                  hide-bottom
                  virtual-scroll
                  :rows-per-page-options="[0]"
                  :virtual-scroll-sticky-size-start="0"
                  >
                  <template v-slot:body="props">
                    <q-tr :props="props" class="q-my-none q-py-none">
                      <q-td key="file" :props="props">{{ props.row.file }}</q-td>
                      <q-td key="timestamp" :props="props">{{ props.row.timestamp }}</q-td>
                      <q-td key="actions" :props="props">
                        <q-btn dense class="q-mx-xs" outline color="primary" size="md" label="Download" @click="clickSystemDownload(props.row.file)" no-caps/>
                      </q-td>
                    </q-tr>
                  </template>
                </q-table>
              </q-card-section>
            </q-card>

            <q-card flat style="max-height: 50vh" class="scroll no-margin q-pa-none">
              <q-card-section class="no-margin q-py-xs" style="min-width: 500px;">
                <div class="text-h6">User files for this module type</div>
                <q-table
                  flat bordered
                  dense
                  :rows="userRows"
                  :columns="userColumns"
                  row-key="file"
                  hide-bottom
                  virtual-scroll
                  :rows-per-page-options="[0]"
                  :virtual-scroll-sticky-size-start="0"
                  >
                  <template v-slot:body="props">
                    <q-tr :props="props" class="q-my-none q-py-none">
                      <q-td key="file" :props="props">{{ props.row.file }}</q-td>
                      <q-td key="timestamp" :props="props">
                        <q-chip dense color="white" text-color="red" v-if="(props.row.obsolete)">{{ props.row.timestamp }}</q-chip>
                        <q-chip dense color="white" text-color="black" v-else>{{ props.row.timestamp }}</q-chip>
                      </q-td>
                      <q-td key="actions" :props="props">
                        <q-btn dense class="q-mx-xs" outline color="primary" size="md" label="Download" @click="clickUserDownload(props.row.file)" no-caps/>
                        <q-btn dense class="q-mx-xs" outline color="primary" size="md" label="Delete" @click="clickDelete(props.row.file)" no-caps/>
                      </q-td>
                    </q-tr>
                  </template>
                </q-table>
              </q-card-section>
            </q-card>

          </q-card-section>
        </q-card>

        <q-card-actions align="right" class="text-primary">
          <q-btn flat label="Toggle current module descriptor view" @click="clickToggleModuleDescriptor()"/>
        </q-card-actions>

        <q-card-section class="q-pa-sm" v-if="showModuleDescriptor">
          <div class="q-pa-xs row">
            <div class="text-body1">Module descriptor<br></div>
            <div class="text-body2">
              <pre>{{ store.state.nodeDescriptors[props.nodeNumber] }}</pre>
            </div>
          </div>
        </q-card-section>

      </q-card-section>

    </q-card>
  </q-dialog>

  <MDFDownloadDialog  v-model='showMDFDownloadDialog'
    :moduleDescriptorFilename = export_filename
  />

  <MDFUploadDialog  v-model='showMDFUploadDialog'
    :nodeNumber = nodeNumber
  />

</template>


<script setup>

import {inject, onBeforeMount, onMounted, onUpdated, computed, watch, ref} from "vue";
import { date, useQuasar, scroll } from 'quasar'
import * as utils from "components/functions/utils.js"
import MDFDownloadDialog from "components/dialogs/MDFDownloadDialog"
import MDFUploadDialog from "components/dialogs/MDFUploadDialog"

const $q = useQuasar()
const store = inject('store')
const logPrefix = 'MDFDialog'
const showMDFDownloadDialog = ref(false)
const showMDFUploadDialog = ref(false)
const export_filename = ref()
const moduleDescriptorFilename = ref()
const moduleDescriptorLocation = ref()
const showModuleDescriptor = ref(false)


const props = defineProps({
  modelValue: { type: Boolean, required: true },
  nodeNumber: { type: Number}
})

const emit = defineEmits(['update:modelValue'])

const model = computed({
  get() { return props.modelValue },
  set(newValue) { emit('update:modelValue', newValue) }
})

// model changes when Dialog opened & closed
watch(model, () => {
  //utils.timeStampedLog(logPrefix + `: WATCH model`)
  showModuleDescriptor.value = false
  update_SYSTEM_rows()
  update_USER_rows()
  getModuleDescriptorFilename()
})


const MDFupdateTimestamp = computed(() =>{
  return store.state.MDFupdateTimestamp
})

watch(MDFupdateTimestamp, () => {
  //utils.timeStampedLog(logPrefix + `: WATCH: MDFupdateTimestamp`)
  update_SYSTEM_rows()
  update_USER_rows()
  getModuleDescriptorFilename()
})


const server_node = computed(() =>{
  return store.state.server.nodes[props.nodeNumber]
})
watch(server_node, () => {
  //utils.timeStampedLog(logPrefix + `: WATCH: server_node`)
  update_SYSTEM_rows()
  update_USER_rows()
})

const getModuleDescriptorFilename = () => {
  moduleDescriptorFilename.value = ''
  moduleDescriptorLocation.value = ''
  try {
    moduleDescriptorFilename.value = store.state.nodeDescriptors[props.nodeNumber].moduleDescriptorFilename
    if (moduleDescriptorFilename.value){
      // no point showing location if no filename
      moduleDescriptorLocation.value = store.state.nodeDescriptors[props.nodeNumber].moduleDescriptorLocation
    }
  } catch {
    //utils.timeStampedLog(logPrefix + `: getModuleDescriptorFilename: no filename for node ` + props.nodeNumber)
  }
}

const systemRows = ref([])

const systemColumns = [
  {name: 'file', field: 'file', required: true, label: 'File', align: 'left', sortable: true},
  {name: 'timestamp', field: 'timestamp', required: true, label: 'Timestamp', align: 'left', sortable: true},
  {name: 'actions', field: 'actions', required: true, label: 'Actions', align: 'left', sortable: false}
]

const userRows = ref([])
const userColumns = [
  {name: 'file', field: 'file', required: true, label: 'File', align: 'left', sortable: true},
  {name: 'timestamp', field: 'timestamp', required: true, label: 'Timestamp', align: 'left', sortable: true},
  {name: 'actions', field: 'actions', required: true, label: 'Actions', align: 'left', sortable: false}
]


const update_SYSTEM_rows = async () => {
  //  await utils.sleep(500)
  //utils.timeStampedLog(logPrefix + `: update_SYSTEM_rows`)
  if (server_node.value != undefined){
    systemRows.value = []
    if (server_node.value.SYSTEM_MDF_List != undefined){
      server_node.value.SYSTEM_MDF_List.forEach(item => {
        systemRows.value.push({"file" : item[0], "timestamp" : utils.TimeStampToText(item[1])})
      })
    }
    // sort rows by file
    systemRows.value.sort(function(a, b){return (a.file < b.file)? -1 : 1;});
  }
}


const update_USER_rows = async () => {
  //await utils.sleep(500)
  //utils.timeStampedLog(logPrefix + `: update_USER_rows`)
  if (server_node.value != undefined){
    userRows.value = []
    if (server_node.value.USER_MDF_List != undefined){
      server_node.value.USER_MDF_List.forEach(userItem => {
        let obsolete = false
        // now lets see if there's a newer version of each user MDF in the system folder
        if (server_node.value.SYSTEM_MDF_List != undefined){
          server_node.value.SYSTEM_MDF_List.forEach(systemItem => {
            if (systemItem[0].toUpperCase() == userItem[0].toUpperCase()){
              // matching file name
              if (systemItem[1] > userItem[1]){
                // system timestamp newer than user timestamp
                obsolete = true
              }
            }
          })
        }
        userRows.value.push({"file" : userItem[0], "timestamp" : utils.TimeStampToText(userItem[1]), "obsolete": obsolete})
      })
    }
    // sort rows by file
    userRows.value.sort(function(a, b){return (a.file < b.file)? -1 : 1;});
  }
}

const refresh_user_list = async () =>{
  await utils.sleep(500)
  store.methods.request_matching_mdf_list(props.nodeNumber, "USER")
}


store.eventBus.on('MATCHING_MDF_LIST', () => {
  if (model.value == true){
    //utils.timeStampedLog(logPrefix + ': MATCHING_MDF_LIST')
    update_SYSTEM_rows()
    update_USER_rows()
  }
})




onBeforeMount(() => {
})

onMounted(() => {
})

onUpdated(() => {
  //console.log("EventTeachDialog onUpdated")
})

/*/////////////////////////////////////////////////////////////////////////////

Click event handlers

/////////////////////////////////////////////////////////////////////////////*/


const clickDelete = (filename) => {
  utils.timeStampedLog(logPrefix + `: clickDelete ` + filename)
  const result = $q.notify({
    message: 'Are you sure you want to delete file ' + filename,
    timeout: 0,
    position: 'center',
    color: 'primary',
    actions: [
      { label: 'YES', color: 'white', handler: async () => {
        store.methods.request_MDF_delete(filename, props.nodeNumber)
      } },
      { label: 'NO', color: 'white', handler: () => { /* ... */ } }
    ]
  })
}

const clickToggleModuleDescriptor = () => {
  utils.timeStampedLog(logPrefix + `: clickToggleModuleDescriptor`)
  showModuleDescriptor.value = showModuleDescriptor.value ? false : true
}

const clickSystemDownload = (filename) => {
  utils.timeStampedLog(logPrefix + `: clickSystemDownload`)
  store.methods.request_MDF_export('SYSTEM', filename)
  export_filename.value = filename
  showMDFDownloadDialog.value = true
}


const clickUserDownload = (filename) => {
  utils.timeStampedLog(logPrefix + `: clickUserDownload`)
  store.methods.request_MDF_export('USER', filename)
  export_filename.value = filename
  showMDFDownloadDialog.value = true
}


const clickUpload = () => {
  utils.timeStampedLog(logPrefix + `: clickUpload`)
  showMDFUploadDialog.value = true
}




</script>

<style scoped>

</style>
