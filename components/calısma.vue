<script setup>
import { ref } from 'vue';

const isim = ref('')
const soyisim = ref('')
const email = ref('')
const password = ref('')
const passwordTekrar = ref('')
const isChecked = ref(false)
const submitted = ref(false)
const snapshot = ref({})

const emit = defineEmits({
    submit: ({ isim, soyisim, email, password }) => {
        if (isim && soyisim && email && password) return true
        console.warn('Tüm alanları doldurun!')
        return false
    }
})

const kayitOl = () => {
    if (password.value !== passwordTekrar.value) {
        console.warn('Şifreler eşleşmiyor!')
        return
    }
    if (!isChecked.value) {
        console.warn('KVKK onaylanmadı!')
        return
    }
    snapshot.value = {
        isim: isim.value,
        soyisim: soyisim.value,
        email: email.value
    }
    submitted.value = true
    emit('submit', {
        isim: isim.value,
        soyisim: soyisim.value,
        email: email.value,
        password: password.value
    })
}
</script>

<template>
    <h1>KAYIT OL FORMU</h1>
    <div class="kayit-form">
        
        <div class="adsoyad">
            <div class="input-grup">
                <label for="isim">Ad</label>
                <input type="text" v-model="isim" id="isim" placeholder="Adınız" autocomplete="given-name" />
            </div>
            <div class="input-grup">
                <label for="soyisim">Soyad</label>
                <input type="text" v-model="soyisim" id="soyisim" placeholder="Soyadınız" autocomplete="family-name" />
            </div>
        </div>

        <div class="input-grup">
            <label for="email">E-posta</label>
            <input type="email" v-model="email" id="email" placeholder="ornek@mail.com" required autocomplete="email" />
        </div>

        <div class="input-grup">
            <label for="password">Şifre</label>
            <input type="password" v-model="password" id="password" placeholder="••••••••" autocomplete="new-password" />
        </div>

        <div class="input-grup">
            <label for="passwordTekrar">Şifre Tekrar</label>
            <input type="password" v-model="passwordTekrar" id="passwordTekrar" placeholder="••••••••" autocomplete="new-password" />
        </div>

        <div class="kvkk">
            <input type="checkbox" v-model="isChecked" id="kvkk" />
            <label for="kvkk">KVKK metnini okudum, kabul ediyorum</label>
        </div>

        <button @click="kayitOl">Kayıt Ol</button>

        <!-- Bilgi Kutusu -->
        <div v-if="submitted" class="info-box">
            <h4>✅ Kayıt Bilgileri</h4>
            <p><strong>Ad:</strong> {{ snapshot.isim }}</p>
            <p><strong>Soyad:</strong> {{ snapshot.soyisim }}</p>
            <p><strong>E-posta:</strong> {{ snapshot.email }}</p>
            <p><strong>Şifre:</strong> {{ password }}</p>
        </div>
    </div>
</template>

<style scoped>
.kayit-form {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-left: 35%;
    margin-top: 50px;
    gap: 20px;
    width: 500px;
    padding: 40px;
    background-color: #1a1a1a;
    border-radius: 12px;
}

h2 {
    color: white;
    font-size: 24px;
    margin: 0;
}

.adsoyad {
    display: flex;
    gap: 20px;
    width: 100%;
}

.input-grup {
    display: flex;
    flex-direction: column;
    gap: 6px;
    width: 100%;
}

label {
    color: #aaa;
    font-size: 13px;
}

input[type="text"],
input[type="email"],
input[type="password"] {
    height: 40px;
    width: 100%;
    padding: 0 12px;
    border: 1px solid #333;
    border-radius: 8px;
    background-color: #2a2a2a;
    color: white;
    font-size: 14px;
    box-sizing: border-box;
}

input:focus {
    outline: none;
    border-color: #555;
}

.kvkk {
    display: flex;
    align-items: center;
    gap: 10px;
    width: 100%;
}

.kvkk label {
    color: #aaa;
    font-size: 13px;
    cursor: pointer;
}

.kvkk input[type="checkbox"] {
    width: 18px;
    height: 18px;
    cursor: pointer;
}

button {
    width: 100%;
    height: 44px;
    background-color: white;
    color: black;
    border: none;
    border-radius: 8px;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: opacity 0.2s;
}

button:hover {
    opacity: 0.85;
}

.info-box {
    width: 100%;
    padding: 16px;
    border: 1px solid #444;
    border-radius: 8px;
    background-color: #2a2a2a;
    box-sizing: border-box;
}

.info-box h4 {
    margin: 0 0 10px;
    color: white;
    font-size: 14px;
}

.info-box p {
    margin: 4px 0;
    font-size: 13px;
    color: #aaa;
}

.info-box strong {
    color: white;
}
h1{
    margin-left: 735px ;
    
}
</style>