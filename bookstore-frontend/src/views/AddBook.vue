<template>
  <div class="container">
    <div class="form-card">
      <h2 class="form-title">Add a New Book</h2>

      <div class="input-grid">
        <div class="input-group">
          <label>Title</label>
          <input v-model="newBook.title" type="text" placeholder="Enter title" required />
        </div>

        <div class="input-group">
          <label>Image URL</label>
          <input v-model="newBook.image" type="text" placeholder="https://..." />
        </div>

        <div class="input-group">
          <label>Editor</label>
          <input v-model="newBook.editor" type="text" />
        </div>

        <div class="input-group">
          <label>Year</label>
          <input v-model="newBook.year" type="number" />
        </div>

        <div class="input-group full-width">
          <label>Description</label>
          <textarea v-model="newBook.description" rows="4"></textarea>
        </div>

        <div class="input-group full-width">
          <label>Author</label>
          <select v-model="newBook.authorId" required>
            <option value="" disabled>Select an author</option>
            <option :value="1">Albert Camus</option>
            <option :value="2">Harper Lee</option>
            <option :value="3">F. Scott Fitzgerald</option>
            <option :value="4">Gabriel Garcia Marquez</option>
            <option :value="5">Herman Melville</option>
            <option :value="6">Leo Tolstoy</option>
          </select>
        </div>
      </div>

      <button class="btn-save" @click="handleSubmit">Ajouter Livre</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const newBook = ref({
  title: '',
  image: '',
  editor: '',
  year: null,
  description: '',
  authorId: null
})

const handleSubmit = async () => {
  const token = localStorage.getItem('token')
  if (!token) {
    alert("Session expirée. Veuillez vous reconnecter.")
    router.push('/login')
    return
  }
  alert("Livre ajouté avec succès !")
  router.push('/books')
}
</script>

<style scoped>
.container {
  padding: 40px;
  display: flex;
  justify-content: center;
  background: #f5f7fb;
  min-height: 100vh;
}

.form-card {
  background: white;
  padding: 32px;
  border-radius: 14px;
  box-shadow: 0 12px 30px rgba(0,0,0,0.08);
  width: 100%;
  max-width: 750px;
  border: 1px solid #eef0f5;
}

.form-title {
  margin-bottom: 25px;
  color: #1a3a8f;
  font-size: 22px;
  font-weight: 700;
  border-bottom: 2px solid #eef0f5;
  padding-bottom: 12px;
}

.input-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}

.full-width {
  grid-column: span 2;
}

label {
  display: block;
  font-weight: 600;
  font-size: 13px;
  margin-bottom: 6px;
  color: #4b5563;
}

input, textarea, select {
  width: 100%;
  padding: 11px 12px;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  background: #f9fafb;
  box-sizing: border-box;
  font-size: 14px;
}

input:focus, textarea:focus, select:focus {
  border-color: #1a3a8f;
  background: white;
  outline: none;
}

.btn-save {
  margin-top: 28px;
  background: linear-gradient(135deg, #1a3a8f, #2196F3);
  color: white;
  padding: 12px 28px;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  font-weight: 600;
  float: right;
  transition: all 0.25s ease;
}

.btn-save:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 30px rgba(42, 82, 152, 0.35);
}
</style>