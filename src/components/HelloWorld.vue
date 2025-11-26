<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
    <h2>Items</h2>
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Name</th>
          <th>Quantity</th>
          <th>Supplier</th>
          <th>Price</th>
          <th>Delivery Time</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in items" :key="item.id">
          <td>{{ item.id }}</td>
          <td>{{ item.name }}</td>
          <td>{{ item.quantity }}</td>
          <td>{{ item.supplier }}</td>
          <td>{{ item.price }}</td>
          <td>{{ item.delivery_time }}</td>
          <td>
            <button @click="editItem(item)">Edit</button>
            <button @click="deleteItem(item.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>

    <h2>Add/Edit Item</h2>
    <form @submit.prevent="saveItem">
      <label for="name">Name:</label>
      <input type="text" id="name" v-model="form.name" required>

      <label for="quantity">Quantity:</label>
      <input type="number" id="quantity" v-model="form.quantity" required>

      <label for="supplier">Supplier:</label>
      <input type="text" id="supplier" v-model="form.supplier">

      <label for="price">Price:</label>
      <input type="number" id="price" step="0.01" v-model="form.price" required>

      <label for="delivery_time">Delivery Time (days):</label>
      <input type="number" id="delivery_time" v-model="form.delivery_time">

      <button type="submit">{{ editing ? 'Update' : 'Add' }} Item</button>
      <button type="button" @click="resetForm" v-if="editing">Cancel</button>
    </form>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'HelloWorld',
  props: {
    msg: String
  },
  data() {
    return {
      items: [],
      form: {
        id: null,
        name: '',
        quantity: 0,
        supplier: '',
        price: 0.00,
        delivery_time: null
      },
      editing: false,
      API_URL: 'http://127.0.0.1:5000' // Your Flask API URL
    };
  },
  created() {
    this.fetchItems();
  },
  methods: {
    async fetchItems() {
      try {
        const response = await axios.get(`${this.API_URL}/items`);
        this.items = response.data;
      } catch (error) {
        console.error("Error fetching items:", error);
      }
    },
    async saveItem() {
      try {
        if (this.editing) {
          await axios.put(`${this.API_URL}/items/${this.form.id}`, this.form);
        } else {
          await axios.post(`${this.API_URL}/items`, this.form);
        }
        this.resetForm();
        this.fetchItems();
      } catch (error) {
        console.error("Error saving item:", error);
      }
    },
    editItem(item) {
      this.form = { ...item }; // Copy item data to form
      this.editing = true;
    },
    async deleteItem(id) {
      try {
        await axios.delete(`${this.API_URL}/items/${id}`);
        this.fetchItems();
      } catch (error) {
        console.error("Error deleting item:", error);
      }
    },
    resetForm() {
      this.form = {
        id: null,
        name: '',
        quantity: 0,
        supplier: '',
        price: 0.00,
        delivery_time: null
      };
      this.editing = false;
    }
  }
};
</script>

<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}
th, td {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: left;
}
th {
  background-color: #f2f2f2;
}
form {
  margin-top: 20px;
  padding: 20px;
  border: 1px solid #eee;
  border-radius: 5px;
}
form label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}
form input[type="text"],
form input[type="number"] {
  width: calc(100% - 22px);
  padding: 8px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
form button {
  padding: 10px 15px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-right: 10px;
}
form button[type="button"] {
    background-color: #f44336;
}
</style>