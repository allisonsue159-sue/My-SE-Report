<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { message } from 'ant-design-vue'
import { RULES, SEED } from './data/original.js'

const STORE='error-to-rule-vue3'
const state=ref({tickets:[],todos:[],cases:[],settings:{},rules:RULES})
const tab=ref('tickets'), query=ref(''), modal=ref(false)
const draft=ref({id:'',type:'',platform:'',errors:[]})
const ticketColumns=[{title:'工单号',dataIndex:'id',key:'id'},{title:'类型',dataIndex:'type',key:'type'},{title:'平台',dataIndex:'platform',key:'platform'},{title:'错误数',key:'count',customRender:({record})=>record.errors?.length||0},{title:'操作',key:'action'}]
const filtered=computed(()=>state.value.tickets.filter(x=>String(x.id).includes(query.value)||String(x.type).toLowerCase().includes(query.value.toLowerCase())))
function persist(){localStorage.setItem(STORE,JSON.stringify(state.value))}
watch(state,persist,{deep:true})
onMounted(()=>{try{const old=localStorage.getItem(STORE)||localStorage.getItem('error-to-rule-v2')||localStorage.getItem('error-to-rule-v1');if(old){const v=JSON.parse(old);state.value={...state.value,...v}}else{state.value.tickets=SEED.map(([id,type,platform,errors])=>({id,type,platform,errors:errors.map(([rule,detail])=>({rule,detail}))}))}}catch(e){message.error('读取本地数据失败')}})
function openNew(){draft.value={id:'',type:'',platform:'',errors:[]};modal.value=true}
function edit(row){draft.value=JSON.parse(JSON.stringify(row));modal.value=true}
function save(){if(!draft.value.id){message.warning('请填写工单号');return}const i=state.value.tickets.findIndex(x=>String(x.id)===String(draft.value.id));if(i<0)state.value.tickets.unshift({...draft.value});else state.value.tickets[i]={...draft.value};modal.value=false;message.success('已保存')}
function remove(row){state.value.tickets=state.value.tickets.filter(x=>x!==row);message.success('已删除')}
function exportData(){const blob=new Blob([JSON.stringify({format:'error-to-rule-backup',version:1,exportedAt:new Date().toISOString(),data:state.value},null,2)],{type:'application/json'});const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='error-to-rule-backup.json';a.click();URL.revokeObjectURL(a.href)}
function importData(e){const file=e.target.files?.[0];if(!file)return;const r=new FileReader();r.onload=()=>{try{const parsed=JSON.parse(r.result);const incoming=parsed.data||parsed;if(!incoming||!Array.isArray(incoming.tickets))throw Error('格式不正确');state.value={...state.value,...incoming};message.success('数据已导入')}catch(err){message.error('导入失败：'+err.message)}e.target.value=''};r.readAsText(file)}
function addError(){draft.value.errors.push({rule:'',detail:''})}
</script>
<template>
  <a-layout class="layout">
    <a-layout-header class="header"><div class="brand">Error to Rule <span>稿件质检数据库</span></div><div class="tools"><a-button @click="exportData">导出 JSON</a-button><label class="import"><a-button>导入 JSON</a-button><input type="file" accept="application/json,.json" @change="importData"></label></div></a-layout-header>
    <a-layout-content class="content">
      <a-card class="hero" :bordered="false"><div class="eyebrow">QUALITY CONTROL WORKSPACE</div><h1>稿件质检数据库</h1><p>集中管理工单、规则与错误案例。数据自动保存在当前浏览器，可通过 JSON 备份迁移。</p><a-statistic title="工单总数" :value="state.tickets.length"/></a-card>
      <a-menu v-model:selectedKeys="tab" mode="horizontal" class="menu"><a-menu-item key="tickets">工单数据库</a-menu-item><a-menu-item key="rules">规则字典</a-menu-item><a-menu-item key="todos">Todo</a-menu-item><a-menu-item key="cases">重点案例</a-menu-item></a-menu>
      <a-card v-if="tab[0]==='tickets'" title="工单记录" class="panel"><template #extra><a-space><a-input v-model:value="query" placeholder="搜索工单号/类型" allow-clear/><a-button type="primary" @click="openNew">新增工单</a-button></a-space></template>
        <a-table :columns="ticketColumns" :data-source="filtered" row-key="id" :pagination="{pageSize:10}"><template #bodyCell="{column,record}"><template v-if="column.key==='action'"><a-space><a @click="edit(record)">编辑</a><a-popconfirm title="确定删除该工单？" @confirm="remove(record)"><a class="danger">删除</a></a-popconfirm></a-space></template></template></a-table>
      </a-card>
      <a-card v-else-if="tab[0]==='rules'" title="规则字典" class="panel"><a-table :data-source="state.rules" :pagination="{pageSize:12}" row-key="id" :columns="[{title:'规则编号',dataIndex:'id'},{title:'原始大类',dataIndex:'cat'},{title:'错误类型',dataIndex:'name'},{title:'规则说明',dataIndex:'full'}]"/></a-card>
      <a-card v-else :title="tab[0]==='todos'?'Todo':'重点错误案例'" class="panel"><a-empty description="该模块的数据结构已预留；可通过备份导入恢复已有数据"/></a-card>
    </a-layout-content>
    <a-modal v-model:open="modal" title="工单信息" @ok="save" ok-text="保存" cancel-text="取消" width="680px">
      <a-form layout="vertical"><a-form-item label="工单号" required><a-input v-model:value="draft.id"/></a-form-item><a-form-item label="类型"><a-input v-model:value="draft.type"/></a-form-item><a-form-item label="平台"><a-input v-model:value="draft.platform"/></a-form-item><a-divider>错误记录</a-divider><div v-for="(err,i) in draft.errors" :key="i" class="error-row"><a-input v-model:value="err.rule" placeholder="规则编号"/><a-input v-model:value="err.detail" placeholder="错误描述"/><a-button danger @click="draft.errors.splice(i,1)">删除</a-button></div><a-button block @click="addError">添加错误</a-button></a-form>
    </a-modal>
  </a-layout>
</template>