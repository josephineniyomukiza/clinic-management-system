<template> 
  <div class="container p-4"> 
    <h1 class="text-center">Clinic System</h1> 
    <div class="row mt-4"> 
      <div class="col-md-3"> 
        <button v-for="t in tabs" :key="t" class="btn w-100 mb-2" :class="view===t?'btn-primary':'btn-outline-primary'" @click="view=t">{{ t }}</button> 
      </div> 
      <div class="col-md-9"> 
        <div v-if="view==='Check-in' && !registered" class="card"> 
          <div class="card-header bg-primary text-white">Register Patient</div> 
          <div class="card-body"> 
            <input v-model="name" placeholder="Full Name" class="form-control mb-2"> 
            <input v-model="id" placeholder="ID (10 digits)" maxlength="10" class="form-control mb-2"> 
            <div v-for="s in symList" :key="s" class="form-check"> 
              <input type="checkbox" :value="s" v-model="selected" class="form-check-input"> 
              <label>{{ s }}</label> 
            </div> 
            <button class="btn btn-primary" @click="register">Submit</button> 
          </div> 
        </div> 
        <div v-else-if="view==='Check-in' && registered" class="card text-center bg-success text-white"> 
          <div class="card-body"> 
            <h2>Registration Successful</h2> 
            <h1>Queue #{{ lastNum }}</h1> 
            <button class="btn btn-light" @click="resetForm">New Patient</button> 
          </div> 
        </div> 
        <div v-else-if="view==='Queue'" class="card"> 
          <div class="card-header bg-info text-white">Patient Queue ({{ patients.length }})</div> 
          <div class="card-body"> 
            <input v-model="search" placeholder="Search patient..." class="form-control mb-2"> 
            <div class="mb-2"> 
              <button class="btn btn-sm btn-warning" @click="deleteTreated" :disabled="treatedCount===0">Delete Treated Patients ({{ treatedCount }})</button> 
              <button class="btn btn-sm btn-danger ms-2" @click="deleteAll" :disabled="patients.length===0">Delete All Patients</button> 
            </div> 
            <table class="table table-striped"> 
              <tbody> 
                <tr v-for="(p,i) in filteredPatients" :key="p.id" :class="{ 'table-success': p.treated }"> 
                  <td>{{ p.queue }}</td> 
                  <td>{{ p.name }}</td> 
                  <td>{{ p.id }}</td> 
                  <td>{{ p.symptoms.join(', ') }}</td> 
                  <td> 
                    <button class="btn btn-sm btn-success me-1" @click="markTreated(i)" :disabled="p.treated">Give Medicine</button> 
                    <button class="btn btn-sm btn-danger" @click="delPatient(i)">Delete</button> 
                  </td> 
                </tr> 
              </tbody> 
            </table> 
          </div> 
        </div> 
        <div v-else-if="view==='Game'" class="card"> 
          <div class="card-header bg-warning">Health Game - NPC Challenge</div> 
          <div class="card-body"> 
            <div class="alert alert-info">{{ gameMsg }}</div> 
            <div v-for="(t,i) in tasks" :key="i" class="form-check"> 
              <input type="checkbox" v-model="tasks[i].done" class="form-check-input"> 
              <label :class="{done:t.done}">{{ t.name }}</label> 
            </div> 
            <button class="btn btn-primary mt-2" @click="playGame">Start NPC Movement</button> 
            <div class="border mt-2 p-2" style="min-height:100px"> 
              <small>NPC Movement Log:</small> 
              <div v-for="log in logs" :key="log">?? {{ log }}</div> 
            </div> 
          </div> 
        </div> 
      </div> 
    </div> 
  </div> 
</template> 
<script setup> 
import { ref, computed } from 'vue' 
const patients = ref([]) 
let counter = 1 
const registered = ref(false) 
const lastNum = ref(0) 
const name = ref('') 
const id = ref('') 
const selected = ref([]) 
const symList = ['Fever', 'Cough', 'Headache', 'Fatigue', 'Sore Throat'] 
const view = ref('Check-in') 
const tabs = ['Check-in', 'Queue', 'Game'] 
const search = ref('') 
const filteredPatients = computed(() => { 
  if (!search.value) return patients.value 
  return patients.value.filter(p => p.name.toLowerCase().includes(search.value.toLowerCase())) 
}) 
const treatedCount = computed(() => patients.value.filter(p => p.treated).length) 
const register = () => { 
  if (!name.value) return alert('Name needed') 
  if (!/\d{10}$/.test(id.value)) return alert('ID must be 10 digits') 
  patients.value.push({ 
    id: Date.now(), 
    queue: counter, 
    name: name.value, 
    nationalID: id.value, 
    symptoms: [...selected.value], 
    time: new Date().toLocaleTimeString(), 
    treated: false 
  }) 
  lastNum.value = counter 
  counter++ 
  registered.value = true 
} 
const resetForm = () => { 
  registered.value = false 
  name.value = '' 
  id.value = '' 
  selected.value = [] 
} 
const delPatient = (idx) => { 
  if (confirm('Delete this patient?')) patients.value.splice(idx, 1) 
} 
const markTreated = (idx) => { 
  patients.value[idx].treated = true 
  alert('Medicine given to ' + patients.value[idx].name) 
} 
const deleteTreated = () => { 
  const count = patients.value.filter(p => p.treated).length 
  if (confirm('Delete ' + count + ' treated patients?')) { 
    patients.value = patients.value.filter(p => !p.treated) 
  } 
} 
const deleteAll = () => { 
  if (confirm('Delete ALL patients?')) { 
    patients.value = [] 
    counter = 1 
  } 
} 
const tasks = ref([ 
  { name: 'Wash hands', done: false }, 
  { name: 'Wear mask', done: false }, 
  { name: 'Keep distance', done: false }, 
  { name: 'Check temperature', done: false } 
]) 
const logs = ref([]) 
const gameMsg = ref('Complete tasks and play') 
const playGame = () => { 
  logs.value = [] 
  const allDone = tasks.value.every(t => t.done) 
  const places = ['Reception', 'Waiting Area', 'Doctor Office', 'Pharmacy', 'Exit'] 
  places.forEach((p, i) => { 
    setTimeout(() => { 
      logs.value.push('NPC moved to: ' + p) 
      if (i === places.length - 1) { 
        gameMsg.value = allDone ? 'SUCCESS! You win!' : 'FAILURE! Try again' 
        alert(gameMsg.value) 
      } 
    }, i * 1000) 
  }) 
} 
</script> 
<style scoped> 
.btn { cursor: pointer; margin: 2px; } 
.card { margin-bottom: 20px; border-radius: 8px; } 
.done { text-decoration: line-through; color: gray; } 
.table-success { background-color: #d4edda; } 
</style> 
