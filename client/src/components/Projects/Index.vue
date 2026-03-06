<script>
import ProjectsService from '../../services/ProjectsService'

export default {
  data () {
    return {
      projects: []
    }
  },
  async mounted () {
    let res = await ProjectsService.index()
    this.projects = res.data
  },
  methods:{
    async deleteProject(project){
      if(confirm("Delete this project?")){
        await ProjectsService.delete(project)
        location.reload()
      }
    }
  }
}
</script>

<template>
<div>
  <h1>Projects</h1>

  <router-link to="/project/create">Create Project</router-link>

  <table border="1">
    <tr>
      <th>Name</th>
      <th>Description</th>
      <th>Status</th>
      <th>Action</th>
    </tr>

    <tr v-for="project in projects" :key="project.id">
      <td>{{ project.name }}</td>
      <td>{{ project.description }}</td>
      <td>{{ project.status }}</td>

      <td>
        <router-link :to="'/project/' + project.id">Show</router-link>
        |
        <router-link :to="'/project/edit/' + project.id">Edit</router-link>
        |
        <button @click="deleteProject(project)">Delete</button>
      </td>
    </tr>

  </table>
</div>
</template>