<script>
import ProjectsService from '../../services/ProjectsService'

export default {

data(){
  return{
    project:{}
  }
},

async mounted(){

  let res = await ProjectsService.show(this.$route.params.projectId)
  this.project = res.data

},

methods:{

async updateProject(){

  await ProjectsService.put(this.project)

  this.$router.push('/projects')

}

}

}
</script>

<template>

<div>

<h1>Edit Project</h1>

<form @submit.prevent="updateProject">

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

<button type="submit">Update</button>

</form>

</div>

</template>