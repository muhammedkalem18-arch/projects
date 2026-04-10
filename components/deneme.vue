<script setup>
import { ref } from 'vue';
let count=ref(0);
let index = ref({ color: 'black', backgroundColor: 'red' })
let arttır=()=>{
    count.value++;
}
let azalt=()=>{
    
    count.value--;
}

</script>
<template>
    <div class="sayac">
        <h1 :style="count > 10 ? index : {}">{{ count }}</h1>
        <button @click="arttır" class="btn">+</button>
        <button @click="azalt" class="btn" :disabled="count<=0">-</button>
        <button @click="count=0" class="btn">SIFIRLA</button>
        
    </div>

</template>
<style >
.sayac{
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    background-color: burlywood;
    width: 500px;
    height: 400px;
    border-radius: 10px;
    border: 3px black solid;
    box-shadow: 3px 3px 6px black;
}
.btn{
    width: 100px;
    height: 40px;
    text-align: center;
    border-radius: 5px;
    font-size: larger;

}
.sayı{
    margin: 30px auto;
    color: black;

}

#app{
    display: flex;
    align-items: center;
    justify-content: center;
    }
</style>
