//TO DO LİST PROJECT


<script setup>
import { ref } from 'vue';
const görev=ref('')
const görevler=ref([])
const yazı=ref("GÖREV TANIMLA...")
const ekle=()=>{
  if (görev.value.trim() === '') return
  görevler.value.push(görev.value);
  görev.value='';
}
const görevsil = (index) => {
  görevler.value.splice(index, 1)
}
</script>
<template>
  <h1>TO DO LİST PROJESİ</h1>
  <div class="todolist">     
        <div class="images">
        <input v-model="görev" type="text" :placeholder="yazı">
        <img @click="ekle" src="@/assets/yes.png" width="30px" height="30px" style="margin-left: 10px;">
        <img @click="kaldır" src="@/assets/cancel.png" alt="delete" width="30px" style="margin-left: 10px;" >
        </div>
    <div class="altbaslık">
    <div  class="görevler" v-for="(value,index) in görevler">
      <p class="kullanıcıgörev"><strong>{{ value }}</strong><img @click="görevsil(index)" class="görevkaldır" src="@/assets/cancel.png" width="30px" height="30px"></p>
      </div> 
    </div>
  </div>
</template>
<style scoped>
.todolist{
  background-color: bisque;
  margin: auto;
  top: 80px;
  width: 700px;
  min-height: 200px;
  height: auto;
  position: relative;
  display: flex;
  flex-direction: column;
  align-items:center;
  justify-content: center;
  box-shadow: 3px 5px 7px black;
  border: 3px green solid;
  border-radius: 15px 15px 5px 5px;
}
.altbaslık{
  display: flex;
  flex-direction: column;
  width: 100%;
  margin-left: 40px;
}
h1{
  position: absolute;
  margin-left: 600px;
}
input{
  width: 400px;
  height: 30px;
  margin-left: -10px;
  border: 2px black solid;
  border-radius: 10px;
  font-size: large;
  font-weight: 600;
  font-family:'Times New Roman', Times, serif;
  padding-left: 10px; 
}
.images{
  display: flex;
  align-items: center;
  margin-top: 10px;
}
.kullanıcıgörev{
  background-color: rgb(36, 196, 111);
  padding-left: 10px;
  border-radius: 10px;
  height: 30px;
  display: inline-flex;
  justify-content:space-between;
  align-items: center;
  min-width: 450px;
  max-width: 550px;
  overflow-wrap: break-word;
  word-break: break-word;
  white-space: normal;
  font-size: 120%;
}
.görevler{
  margin-top: 20px;
}
</style>

