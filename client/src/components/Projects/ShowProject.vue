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

}

}
</script>

<template>

<div>

<h1>Project Detail</h1>

<p>Name : {{project.name}}</p>

<p>Description : {{project.description}}</p>

<p>Status : {{project.status}}</p>

<p>Start Date : {{project.startDate}}</p>

<p>End Date : {{project.endDate}}</p>

</div>

</template>