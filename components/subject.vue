<script setup>

import { ref,reactive } from 'vue';

const eleman=reactive({
    isim:"muhammed",
    soyisim:"kalemoğlu",
    age:20
})

const deger=ref(false)
const data=ref({})
const kullanicilar = ref([])
const isCheck=ref(false)
const veriAl = async () => {
    const res = await fetch("http://localhost:3000/api/kullanicilar")
    kullanicilar.value = await res.json()
    isCheck.value=true
}
const vericek= async()=>{
    const veri=await fetch('https://jsonplaceholder.typicode.com/posts/1/comments')
    data.value=await veri.json();
    deger.value=true;
    
    
    
}


</script>
<template>
    

    <button @click="vericek">TIKLA</button><br><br><br>
    <Transition name="taper">
        <h2 v-if="deger">{{ data[2] }}</h2>
    </Transition>
    <button @click="veriAl">BACKEND VERİAL</button>
    <h2 v-if="isCheck">{{ kullanicilar[0].isim }}</h2>
</template>
<style scoped>
.taper-enter-from{
    opacity: 0;
}
.taper-enter-to{
    opacity: 1;
}
.taper-enter-active{
    transition: opacity 2s ease-in-out;
}
button{
    color: white;
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
    font-size: larger;
    font-weight: 600;
    background-color: black;
    width: 120px;
    height: 30px;
    border-radius: 30px;

}


</style>