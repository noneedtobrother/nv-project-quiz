<script>
import ProjectsService from '../../services/ProjectsService'

export default {
  data(){
    return{
      project:{
        name:'',
        description:'',
        status:'',
        startDate:'',
        endDate:''
      }
    }
  },

  methods:{
    async createProject(){
      await ProjectsService.post(this.project)
      this.$router.push('/projects')
    }
  }
}
</script>

<template>

<div>
<h1>Create Project</h1>

<form @submit.prevent="createProject">

Name
<input v-model="project.name"/>

<br>

Description
<input v-model="project.description"/>

<br>

Status
<input v-model="project.status"/>

<br>

Start Date
<input type="date" v-model="project.startDate"/>

<br>

End Date
<input type="date" v-model="project.endDate"/>

<br><br>

<button type="submit">Create</button>

</form>
</div>

</template>