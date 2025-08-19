<template>
  <div class="dashboard">
    <h2>User Dashboard</h2>

    <table border="1" cellpadding="8">
      <thead>
        <tr>
          <th>No</th>
          <th>Full Name</th>
          <th>Username</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(user, index) in users" :key="user.id">
          <td>{{ index + 1 }}</td>
          <td v-if="editId !== user.id">{{ user.fname }} {{ user.lname }}</td>
          <td v-else>
            <input v-model="editForm.fname" placeholder="First Name" />
            <input v-model="editForm.lname" placeholder="Last Name" />
          </td>
          <td v-if="editId !== user.id">{{ user.username }}</td>
          <td v-else>
            <input v-model="editForm.username" placeholder="Username" />
          </td>
          <td>
            <button v-if="editId !== user.id" @click="startEdit(user)">Edit</button>
            <button v-else @click="saveEdit(user.id)">Save</button>
            <button v-if="editId === user.id" @click="cancelEdit">Cancel</button>
            <button @click="deleteUser(user.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const users = ref([]);
const editId = ref(null);
const editForm = ref({ fname: '', lname: '', username: '' });

const fetchUsers = async () => {
  const res = await fetch('http://localhost:3000/users');
  users.value = await res.json();
};

const startEdit = (user) => {
  editId.value = user.id;
  editForm.value = { ...user };
};

const cancelEdit = () => {
  editId.value = null;
  editForm.value = { fname: '', lname: '', username: '' };
};

const saveEdit = async (id) => {
  await fetch(`http://localhost:3000/users/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(editForm.value),
  });
  editId.value = null;
  fetchUsers();
};

const deleteUser = async (id) => {
  if (confirm('คุณต้องการลบ user นี้ใช่หรือไม่?')) {
    await fetch(`http://localhost:3000/users/${id}`, { method: 'DELETE' });
    fetchUsers();
  }
};

onMounted(fetchUsers);
</script>

<style scoped>
.dashboard {
  max-width: 1000px;
  margin: 40px auto;
  padding: 30px;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.08);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h2 {
  text-align: center;
  margin-bottom: 30px;
  font-size: 28px;
  color: #2c3e50;
}

table {
  width: 100%;
  border-collapse: collapse;
  background-color: #fdfdfd;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 0 8px rgba(0,0,0,0.05);
}

thead {
  background-color: #4a90e2;
  color: white;
  text-align: left;
}

th, td {
  padding: 14px 18px;
  border-bottom: 1px solid #eaeaea;
}

tbody tr:nth-child(even) {
  background-color: #f9f9f9;
}

tbody tr:hover {
  background-color: #ecf3fc;
  transition: background-color 0.3s ease;
}

button {
  margin: 4px 4px;
  padding: 6px 14px;
  font-size: 14px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

button:hover {
  opacity: 0.9;
}

button:nth-child(1) { background-color: #2ecc71; }  /* Edit */
button:nth-child(2) { background-color: #2980b9; }  /* Save */
button:nth-child(3) { background-color: #95a5a6; }  /* Cancel */
button:nth-child(4) { background-color: #e74c3c; }  /* Delete */

input[type="text"], input[type="text"] {
  padding: 6px 10px;
  margin: 4px 0;
  width: 90%;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

@media (max-width: 768px) {
  .dashboard {
    padding: 15px;
  }

  table, thead, tbody, th, td, tr {
    display: block;
  }

  thead {
    display: none;
  }

  tr {
    margin-bottom: 15px;
    border-radius: 10px;
    background: #fdfdfd;
    box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  }

  td {
    position: relative;
    padding-left: 50%;
    text-align: left;
    border: none;
  }

  td::before {
    position: absolute;
    top: 14px;
    left: 16px;
    font-weight: bold;
    color: #333;
    white-space: nowrap;
  }

  td:nth-of-type(1)::before { content: "No"; }
  td:nth-of-type(2)::before { content: "Full Name"; }
  td:nth-of-type(3)::before { content: "Username"; }
  td:nth-of-type(4)::before { content: "Actions"; }
}


</style>
