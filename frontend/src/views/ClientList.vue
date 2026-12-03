<template>
  <Container>
    <P-ProgressSpinner v-if="clientLoading" class="mt-8" />
    <div v-else class="h-85/100">
      <P-DataTable
        v-model:filters="filters"
        paginator
        scrollable
        removable-sort
        class="client-data-table"
        scroll-height="flex"
        filter-display="row"
        :value="clientStore.clients"
        :rows="10"
        :rows-per-page-options="[5, 10, 20, 50, 100]"
        table-style="table-layout: fixed; width: 100%; min-width: 44rem"
      >
        <template #empty>Não existem clientes registados</template>
        <template #header>
          <div class="flex justify-end">
            <P-IconField>
              <P-InputIcon>
                <Icon icon="search" />
              </P-InputIcon>
              <P-InputText v-model="filters['global'].value" placeholder="Procurar" />
            </P-IconField>
          </div>
        </template>

        <P-Column class="w-[7rem]" sortable field="id" header="Código">
          <template #filter="{ filterModel, filterCallback }">
            <P-InputText
              v-model="filterModel.value"
              fluid
              placeholder="Código"
              @input="filterCallback()"
            />
          </template>
        </P-Column>
        <P-Column class="w-[12rem]" sortable field="banner" header="Banner">
          <template #filter="{ filterModel, filterCallback }">
            <P-MultiSelect
              v-model="filterModel.value"
              filter
              fluid
              :options="banners"
              option-label="label"
              option-value="value"
              placeholder="Banner"
              @change="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <span class="break-words">{{ data.banner }}</span>
          </template>
        </P-Column>
        <P-Column sortable field="name" header="Nome">
          <template #filter="{ filterModel, filterCallback }">
            <P-InputText
              v-model="filterModel.value"
              fluid
              placeholder="Nome"
              @input="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <span class="break-words">{{ data.name }}</span>
          </template>
        </P-Column>
        <P-Column class="w-[10rem]" sortable field="city" header="Cidade">
          <template #filter="{ filterModel, filterCallback }">
            <P-InputText
              v-model="filterModel.value"
              fluid
              placeholder="Cidade"
              @input="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <span class="break-words">{{ data.city }}</span>
          </template>
        </P-Column>
        <P-Column class="w-[9rem]">
          <template #body="{ data }">
            <RowActions>
              <RowAction icon="visibility" label="Ver cliente" @click="openClientInfo(data)" />
              <RowAction
                v-if="canManage"
                icon="edit"
                label="Editar cliente"
                @click="editClient(data)"
              />
              <RowAction
                v-if="canAnnotate"
                icon="sticky_note_2"
                label="Nota do cliente"
                @click="showClientNote(data)"
              />
            </RowActions>
          </template>
        </P-Column>
      </P-DataTable>
    </div>
    <template #actions>
      <div class="flex gap-2 flex-wrap">
        <P-Button label="Atualizar" severity="secondary" @click="refresh" />
        <P-Button
          v-if="canManage"
          label="Adicionar Cliente"
          severity="primary"
          @click="addClient"
        />
        <P-Button
          v-if="canManage"
          label="Carregar Clientes"
          severity="primary"
          @click="showUpload"
        />
        <P-Button
          v-if="canManage"
          label="Descarregar pedidos"
          severity="primary"
          :loading="exporting"
          :disabled="exporting"
          @click="downloadRequests"
        />
      </div>
      <FileUpload
        v-if="canManage"
        v-model="uploading"
        accept="text/csv"
        title="Carregar Clientes"
        :multiple="false"
        :max-files="1"
        :uploader="importClients"
      />
    </template>
    <ClientManagement v-model="manageMode" :client="selectedClient" />
    <ClientNote v-model="annotating" :client="selectedClient" />
  </Container>
</template>

<script lang="ts" setup>
import { FilterMatchMode, FilterService } from "@primevue/core/api";
import { useToast } from "primevue/usetoast";
import { computed, onMounted, ref, watch } from "vue";
import { useRoute, useRouter, type LocationQueryRaw } from "vue-router";

import { Client } from "@router/backend/services/client/types";
import { useAuthStore } from "@stores/auth";
import { useClientStore } from "@stores/clients";
import { useRequestStore } from "@stores/requests";
import { ManageMode, downloadBlob } from "@/utils";

FilterService.register("bannerIn", (value: string | null | undefined, filter: string[] | null) => {
  if (!filter || filter.length === 0) return true;
  return filter.includes(value ?? "");
});

const route = useRoute();
const router = useRouter();

const TITLE = "Lista de Clientes";
const IMPORT_TITLE = "Importação de Clientes";
const EXPORT_TITLE = "Exportação de Pedidos";

const authStore = useAuthStore();
const clientStore = useClientStore();
const clientLoading = ref(false);
const requestStore = useRequestStore();
const toast = useToast();

const banners = computed(() => {
  const unique = new Set(clientStore.clients.map((c) => c.banner ?? ""));
  const options: { label: string; value: string }[] = [];

  if (unique.has("")) {
    options.push({ label: "Sem banner", value: "" });
  }

  for (const banner of unique) {
    if (banner !== "") {
      options.push({ label: banner, value: banner });
    }
  }

  return options;
});

const canAnnotate = authStore.isCdr() || authStore.isAdmin();

const canManage = authStore.isSafilo() || authStore.isAdmin();
const manageMode = ref<ManageMode>(ManageMode.None);

const annotating = ref(false);

const uploading = ref(false);
const exporting = ref(false);

const selectedClient = ref<Client>(new Client());

onMounted(async () => {
  await refresh();
});

async function refresh() {
  clientLoading.value = true;
  try {
    const response = await clientStore.getClients();

    if (!response.success) {
      toast.add({
        severity: "error",
        summary: TITLE,
        detail: "Não foi possível obter a lista de clientes",
        life: 10000,
      });
    }
  } finally {
    clientLoading.value = false;
  }
}

async function downloadRequests() {
  exporting.value = true;
  const response = await requestStore.exportRequests();
  exporting.value = false;

  if (response.success) {
    downloadBlob(response.content as Blob, "pedidos.csv");

    toast.add({
      severity: "success",
      summary: EXPORT_TITLE,
      detail: "Pedidos descarregados com sucesso",
      life: 5000,
    });
  } else {
    toast.add({
      severity: "error",
      summary: EXPORT_TITLE,
      detail: response.content as string,
      life: 10000,
    });
    console.error(response);
  }
}

const filters = ref({
  global: { value: null as string | null, matchMode: FilterMatchMode.CONTAINS },
  id: { value: null as string | null, matchMode: FilterMatchMode.STARTS_WITH },
  banner: { value: null as string[] | null, matchMode: "bannerIn" },
  name: { value: null as string | null, matchMode: FilterMatchMode.STARTS_WITH },
  city: { value: null as string | null, matchMode: FilterMatchMode.STARTS_WITH },
});

async function addClient() {
  selectedClient.value = new Client();
  manageMode.value = ManageMode.Add;
}

// Initialize table filters from the URL (?id=, ?banner=, ?name=, ?city=)
if (route.query.id) {
  filters.value.id.value = [route.query.id].flat()[0];
}
if (route.query.banner) {
  filters.value.banner.value = [route.query.banner].flat().filter((v): v is string => v !== null);
}
if (route.query.name) {
  filters.value.name.value = [route.query.name].flat()[0];
}
if (route.query.city) {
  filters.value.city.value = [route.query.city].flat()[0];
}

function updateFilterURL() {
  const query: LocationQueryRaw = {};

  const entries: Array<[string, string | string[] | null]> = [
    ["id", filters.value.id.value],
    ["banner", filters.value.banner.value],
    ["name", filters.value.name.value],
    ["city", filters.value.city.value],
  ];

  for (const [key, value] of entries) {
    if (value === null || value === "" || (Array.isArray(value) && value.length === 0)) continue;
    query[key] = Array.isArray(value) ? value : String(value);
  }

  router.replace({ query: query });
}

watch(filters, () => updateFilterURL(), { deep: true });

async function importClients(file: File) {
  const response = await clientStore.importClients(file);

  if (response.success) {
    toast.add({
      severity: "success",
      summary: IMPORT_TITLE,
      detail: "Clientes importados com sucesso",
      life: 10000,
    });
  } else {
    toast.add({
      severity: "error",
      summary: IMPORT_TITLE,
      detail: "Ocorreu um erro ao carregar o ficheiro de clientes",
      life: 10000,
    });
    console.error(response);
  }
}

function showClientNote(client: Client) {
  selectedClient.value = client;
  annotating.value = true;
}

function openClientInfo(client: Client) {
  router.push({ name: "client", query: { id: client.id } });
}

async function editClient(client: Client) {
  selectedClient.value = client;
  manageMode.value = ManageMode.Edit;
}

function showUpload() {
  uploading.value = true;
}
</script>

<style lang="scss">
.client-data-table {
  max-height: calc(100vh - 300px);
  display: flex;
  flex-direction: column;
}
</style>
