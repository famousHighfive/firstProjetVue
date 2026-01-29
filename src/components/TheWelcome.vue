<script setup>
import { computed, ref } from 'vue';

let id = 1;
const users = ref([])

// Recuperation des entrées utilisateurs
const name = ref();
const email = ref();
const status = ref();
const search = ref();

function submitForm(){

  if(name.value.trim() === '') return
  if(email.value.trim() === '') return
  if(status.value.trim() === '') return

  // Ajouter au tableau principal
  users.value.push({
    id: id++,
    name: name.value.trim(),
    email: email.value.trim(),
    status: status.value.trim()
  })

  // Reinitialiser les champs
    name.value = ""
    email.value = ""
    status.value = ""
      
}

function deleteUser(user){
  users.value = users.value.filter(t => t.id !== user.id)
}

const filteredUser =computed(() => {
  return search.value ? users.value.filter((t) => t.name.toLowerCase().includes(search.value.toLowerCase())) : users.value
})

let total = computed(() => users.value.length)

let totalActif = computed(() => users.value.filter((t) => t.status === 'actif').length)

</script>


<template>

<h1>Gestion des participants</h1>

<form @submit.prevent="submitForm" id="form">
  <input type="text" v-model="name" placeholder="Nom">
  <input type="email" v-model="email" placeholder="Email">
  <!-- je veux un select qui selectionne un seul element -->
   <select v-model="status">
    <option disabled value="">-- Statut --</option>
    <option value="actif">ACTIF</option>
    <option value="inactif">INACTIF</option>
   </select>
   <!-- disabled pour le boutton  -->
   <button :disabled="(!name || !email || !status)" type="submit">Ajouter</button>
</form>



<div class="container" v-if="total > 0">
  <!-- Affichage des options supplémentaires -->
<div class="info">
    <p>Total: {{ total }}</p>
    <p>Actif: {{ totalActif }}</p>

 <!-- recherche -->
  <input type="text" v-model="search" placeholder="Rechercher un participant">
</div>

  <!-- Affichage des donnes -->
   <ul v-for="user in filteredUser" :key="user.id">
  <li>{{ users.indexOf(user) + 1 }}
    <span>-- {{ user.name }} -- {{ user.email }}</span>
    <span :class="user.status === 'actif' ? 'green' : 'red'">{{ user.status }}</span>
    <span @click="deleteUser(user)" class="btnDel">✖</span></li>
 </ul>
</div>
<div v-else class="container">
  <div class="iconError">❌</div>
  <p class="singleP">Aucun utilisateur actuellement</p>
</div>

</template>


<style scoped>
h1{
  text-align: center;
}

#form{
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  width: 60%;
  margin: auto;
}

#form input, select, button{
  padding: 0.6rem;
}

#form button{
  border-radius: 8px;
  cursor: pointer;
}

ul{
background-color: lightblue;
  padding: 1rem;
  list-style: none;
}

li{
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 2.5rem;
  font-size: 2rem;
}

.green{
  background-color: greenyellow;
  color: white;
  padding: 5px;
  border-radius: 8px;
}
.red{
  background-color: red;
  color: white;
  padding: 5px;
  border-radius: 8px;
}

.btnDel{
  cursor: pointer;
}

.info{
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding-top: 1rem;
}

.info p{
  font-size: 1.5rem;
  font-weight: 600;
}

.info input{
  border-radius: 8px;
  border: 1px solid gray;
  padding: 0.6rem;
  margin-bottom: 1rem;
}

.container{
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding-top: 2rem;
}

.singleP{
  font-size: 1.6rem;
}

.iconError{
  border: 1px solid gray;
  padding: 0.6rem;
  border-radius: 50px;
  margin-top: 2rem;
}
</style>