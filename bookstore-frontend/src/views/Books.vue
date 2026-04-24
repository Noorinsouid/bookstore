<template>
  <div class="page-container">
    <div class="header-row">
      <h1>Collection de Livres</h1>
      <button v-if="isAdmin" class="btn-open-modal" @click="isModalOpen = true">
        + Ajouter un livre
      </button>
    </div>

    <!-- Filtres -->
    <div class="filters">
      <div class="filter-group">
        <label>Start Year</label>
        <input type="number" v-model="startYear" placeholder="Start Year" />
      </div>
      <div class="filter-group">
        <label>End Year</label>
        <input type="number" v-model="endYear" placeholder="End Year" />
      </div>
      <button @click="filterBooks">Search</button>
    </div>

    <!-- Grille de livres -->
    <div class="books-list">
      <div v-for="book in filteredBooks" :key="book.id" class="book-card">
        <div class="heart" @click="toggleFavorite(book)">
          {{ book.isFavorite ? '❤️' : '🤍' }}
        </div>
        <img :src="book.cover" :alt="book.title" />
        <h3>{{ book.title }}</h3>
        <p><b>Year:</b> {{ book.year }}</p>
        <p v-if="book.editor"><b>Editor:</b> {{ book.editor }}</p>
        <button @click="addToFavourites(book)">Add To Favourites</button>
      </div>
    </div>

    <!-- Modal Add Book (admin only) -->
    <div v-if="isModalOpen && isAdmin" class="modal-overlay" @click.self="isModalOpen = false">
      <div class="modal-card">
        <div class="modal-header">
          <h2>Add New Book</h2>
          <button class="close-x" @click="isModalOpen = false">&times;</button>
        </div>
        <div class="form-grid">
          <div class="input-group">
            <label>Title</label>
            <input v-model="newBook.title" type="text" required />
          </div>
          <div class="input-group">
            <label>Image URL</label>
            <input v-model="newBook.image" type="text" />
          </div>
          <div class="input-group">
            <label>Editor</label>
            <input v-model="newBook.editor" type="text" />
          </div>
          <div class="input-group">
            <label>Year</label>
            <input v-model="newBook.year" type="number" required />
          </div>
          <div class="input-group full-width">
            <label>Description</label>
            <textarea v-model="newBook.description"></textarea>
          </div>
          <div class="input-group full-width">
            <label>Author</label>
            <select v-model="newBook.authorId" required>
              <option value="" disabled>Select author</option>
              <option :value="1">Albert Camus</option>
              <option :value="2">Harper Lee</option>
              <option :value="3">F. Scott Fitzgerald</option>
              <option :value="4">Gabriel Garcia Marquez</option>
              <option :value="5">Herman Melville</option>
              <option :value="6">Leo Tolstoy</option>
            </select>
          </div>
        </div>
        <div class="modal-actions">
          <button class="btn-cancel" @click="isModalOpen = false">Cancel</button>
          <button class="btn-save" @click="addBook">Ajouter Livre</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const isModalOpen = ref(false)
const startYear = ref('')
const endYear = ref('')

const role = ref(localStorage.getItem("role"))
const isAdmin = computed(() => role.value === "admin" || role.value === "ROLE_ADMIN")

const books = ref([
  { id: 1, title: 'The Outsider', year: 1942, cover: 'https://covers.openlibrary.org/b/id/8739161-L.jpg', editor: 'Secker & Warburg', isFavorite: false },
  { id: 2, title: 'To Kill a Mockingbird', year: 1960, cover: 'https://covers.openlibrary.org/b/id/8228691-L.jpg', editor: 'J.B. Lippincott', isFavorite: false },
  { id: 3, title: 'The Great Gatsby', year: 1925, cover: 'https://covers.openlibrary.org/b/id/7222246-L.jpg', editor: "Scribner's", isFavorite: false },
  { id: 4, title: '100 Years of Solitude', year: 1967, cover: 'https://covers.openlibrary.org/b/id/8701164-L.jpg', editor: 'Harper & Row', isFavorite: false },
  { id: 5, title: 'Moby Dick', year: 1851, cover: 'https://covers.openlibrary.org/b/id/8739166-L.jpg', editor: 'Harper & Brothers', isFavorite: false },
  { id: 6, title: 'War and Peace', year: 1869, cover: 'https://covers.openlibrary.org/b/id/8739165-L.jpg', editor: 'The Russian Messenger', isFavorite: false },
])

const filteredBooks = ref([...books.value])

const newBook = ref({ title: '', image: '', editor: '', year: null, description: '', authorId: null })

function filterBooks() {
  filteredBooks.value = books.value.filter(book => {
    const afterStart = startYear.value ? book.year >= startYear.value : true
    const beforeEnd = endYear.value ? book.year <= endYear.value : true
    return afterStart && beforeEnd
  })
}

function toggleFavorite(book) {
  book.isFavorite = !book.isFavorite
}

function addToFavourites(book) {
  const favourites = JSON.parse(localStorage.getItem('favourites') || '[]')
  if (!favourites.find(f => f.id === book.id)) {
    favourites.push(book)
    localStorage.setItem('favourites', JSON.stringify(favourites))
    alert(`"${book.title}" ajouté aux favoris !`)
  } else {
    alert(`"${book.title}" est déjà dans vos favoris !`)
  }
}

function addBook() {
  books.value.push({
    id: books.value.length + 1,
    title: newBook.value.title,
    editor: newBook.value.editor,
    year: newBook.value.year,
    cover: newBook.value.image,
    isFavorite: false
  })
  filteredBooks.value = [...books.value]
  isModalOpen.value = false
  newBook.value = { title: '', image: '', editor: '', year: null, description: '', authorId: null }
}
</script>

<style scoped>
.page-container {
  padding: 40px;
  background: #f6f7fb;
  min-height: 100vh;
}

.header-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.header-row h1 {
  font-size: 28px;
  font-weight: 700;
}

.filters {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 30px;
  background: white;
  padding: 15px;
  border-radius: 8px;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.filter-group label {
  font-size: 13px;
  color: #666;
}

.filter-group input {
  border: 1px solid #ccc;
  padding: 8px;
  border-radius: 4px;
  width: 150px;
}

.filters button {
  background: #1a3a8f;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 18px;
}

.btn-open-modal {
  background: #1a3a8f;
  color: white;
  border: none;
  padding: 12px 18px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
}

.books-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.book-card {
  background: white;
  border-radius: 14px;
  padding: 15px;
  text-align: center;
  box-shadow: 0 6px 18px rgba(0,0,0,0.05);
  position: relative;
}

.book-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 4px;
}

.book-card h3 {
  margin: 10px 0 5px;
  color: #1a3a8f;
  font-size: 15px;
}

.book-card p {
  color: #444;
  margin-bottom: 5px;
  font-size: 13px;
}

.book-card button {
  border: 1px solid #1a3a8f;
  background: white;
  color: #1a3a8f;
  padding: 8px 20px;
  border-radius: 5px;
  cursor: pointer;
  width: 100%;
  margin-top: 8px;
}

.book-card button:hover {
  background: #1a3a8f;
  color: white;
}

.heart {
  position: absolute;
  top: 10px;
  right: 10px;
  font-size: 20px;
  cursor: pointer;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-card {
  background: white;
  width: 520px;
  padding: 25px;
  border-radius: 16px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.15);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 15px;
}

.close-x {
  background: none;
  border: none;
  font-size: 22px;
  cursor: pointer;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

.full-width {
  grid-column: span 2;
}

.input-group label {
  font-size: 12px;
  font-weight: 600;
  color: #6b7280;
  display: block;
  margin-bottom: 5px;
}

input, textarea, select {
  width: 100%;
  padding: 10px;
  border-radius: 10px;
  border: 1px solid #e5e7eb;
  background: #f9fafb;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
}

.btn-cancel {
  background: #f3f4f6;
  border: none;
  padding: 10px 15px;
  border-radius: 10px;
  cursor: pointer;
}

.btn-save {
  background: #1a3a8f;
  border: none;
  padding: 10px 18px;
  border-radius: 10px;
  color: white;
  cursor: pointer;
}
</style>