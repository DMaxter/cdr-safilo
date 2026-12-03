<template>
  <Container>
    <P-ProgressSpinner v-if="requestLoading" class="mt-8" />
    <div v-else>
      <P-DataTable
        v-model:filters="filters"
        paginator
        scrollable
        removable-sort
        class="request-data-table"
        scroll-height="flex"
        filter-display="row"
        sort-field="id"
        :sort-order="-1"
        :value="requestStore.requests"
        :rows="25"
        :rows-per-page-options="[10, 25, 50, 100]"
        table-style="table-layout: fixed; width: 100%; min-width: 92rem"
        responsive-layout="scroll"
      >
        <template #empty>Não existem pedidos registados</template>

        <P-Column class="w-[10rem]" sortable field="id" header="ID" filter>
          <template #filter="{ filterModel, filterCallback }">
            <P-InputText
              v-model="filterModel.value"
              fluid
              type="number"
              placeholder="ID"
              @input="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <div class="text-right">{{ data.id }}</div>
          </template>
        </P-Column>
        <P-Column class="w-[10rem]" field="status" header="Estado" sortable filter>
          <template #filter="{ filterModel, filterCallback }">
            <P-MultiSelect
              v-model="filterModel.value"
              filter
              fluid
              :options="states"
              placeholder="Estado"
              option-label="name"
              option-value="value"
              @change="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <P-Tag rounded :class="getStatusClass(data.status)">
              <Icon :icon="getStatusIcon(data.status)" />
              <span>{{ states.find((s) => s.value === data.status)?.name }}</span>
            </P-Tag>
          </template>
        </P-Column>
        <P-Column
          class="w-[15rem]"
          field="client.name"
          filter-field="client.id"
          header="Cliente"
          sortable
          filter
        >
          <template #filter="{ filterModel, filterCallback }">
            <P-MultiSelect
              v-model="filterModel.value"
              filter
              fluid
              :options="clients"
              option-label="name"
              option-value="id"
              placeholder="Cliente"
              @change="filterCallback()"
            />
          </template>
        </P-Column>
        <P-Column class="w-[10rem]" field="brand.name" header="Marca" sortable filter>
          <template #filter="{ filterModel, filterCallback }">
            <P-MultiSelect
              v-model="filterModel.value"
              filter
              fluid
              :options="brands"
              placeholder="Marca"
              @change="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <span>{{ data.brand?.name }}</span>
          </template>
        </P-Column>
        <P-Column
          class="w-[12rem]"
          header="Material"
          filter
          :filter-function="filterByMaterials"
          filter-field="materialNames"
        >
          <template #filter="{ filterModel, filterCallback }">
            <P-MultiSelect
              v-model="filterModel.value"
              filter
              fluid
              :options="materials"
              placeholder="Material"
              @change="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <span>{{ materialNamesOf(data).join(", ") }}</span>
          </template>
        </P-Column>
        <P-Column class="w-[10rem]" field="userEmail" header="Comercial" sortable filter>
          <template #filter="{ filterModel, filterCallback }">
            <P-MultiSelect
              v-model="filterModel.value"
              filter
              fluid
              :options="commercialsFilterOptions"
              placeholder="Comercial"
              @change="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <span>{{ data.user }}</span>
          </template>
        </P-Column>
        <P-Column class="w-[15rem]" field="created" header="Data de Criação" sortable filter>
          <template #filter="{ filterModel, filterCallback }">
            <P-DatePicker
              v-model="filterModel.value"
              fluid
              selection-mode="range"
              :manual-input="false"
              date-format="dd/mm/yy"
              placeholder="Data de Criação"
              :show-button-bar="true"
              @date-select="filterCallback()"
              @hide="filterCallback()"
            />
          </template>
          <template #body="{ data }">
            <span>
              {{ data.created ? new Date(data.created).toLocaleString("pt-PT") : "—" }}
            </span>
          </template>
        </P-Column>
        <P-Column class="w-[12rem]">
          <template #body="{ data }">
            <RowActions>
              <RowAction icon="visibility" label="Ver resumo" @click="showSummary(data)" />
              <RowAction icon="open_in_new" label="Ver detalhes" @click="openDetails(data)" />
              <RowAction
                v-if="canEdit(data)"
                icon="edit"
                label="Editar"
                @click="editRequest(data)"
              />
              <RowAction
                v-if="canCancel(data)"
                icon="cancel"
                label="Cancelar"
                @click="confirmCancel(data)"
              />
            </RowActions>
          </template>
        </P-Column>
      </P-DataTable>
    </div>
    <RequestSummary v-model="summary" :request="selectedRequest" @changed="onWaybillChanged" />
    <template #actions>
      <P-Button v-if="isCommercial" severity="secondary" @click="toggleOwnRequests">
        {{ ownRequestsOnly ? "Ver todos os pedidos" : "Ver só os meus pedidos" }}
      </P-Button>
    </template>
  </Container>
</template>

<script lang="ts" setup>
import { FilterMatchMode, FilterService } from "@primevue/core/api";
import { useConfirm } from "primevue/useconfirm";
import { useToast } from "primevue/usetoast";
import { computed, onMounted, ref, watch } from "vue";
import { useRoute, useRouter, type LocationQueryRaw } from "vue-router";

import { statusItems } from "@/maps";
import { useAuthStore } from "@stores/auth";
import { useClientStore } from "@stores/clients";
import { useRequestStore } from "@stores/requests";
import { useRequestAccess } from "@/composables/useRequestAccess";
import { Client } from "@router/backend/services/client/types";
import { Request, Status } from "@router/backend/services/request/types";
import { getStatusIcon, getStatusClass } from "@/utils";

// Custom match mode: a request matches when any of its slot materials is selected.
FilterService.register("materialIn", (value: unknown, filter: unknown) => {
  if (!filter || (Array.isArray(filter) && filter.length === 0)) return true;
  const materials = Array.isArray(value) ? value : [];
  const filterValues = Array.isArray(filter) ? filter : [filter];
  return filterValues.some((name) => materials.includes(name as string));
});

function filterByMaterials(value: unknown, filter: unknown): boolean {
  if (!filter || (Array.isArray(filter) && filter.length === 0)) return true;
  const materials = Array.isArray(value) ? value : [];
  const filterValues = Array.isArray(filter) ? filter : [filter];
  return filterValues.some((name) => materials.includes(name as string));
}

function materialNamesOf(request: Partial<Request>): string[] {
  if (Array.isArray(request.materialNames)) {
    return request.materialNames;
  }

  return typeof request.getMaterials === "function" ? request.getMaterials() : [];
}

const confirm = useConfirm();
const toast = useToast();

const requestStore = useRequestStore();
const { canCancel, canEdit } = useRequestAccess();

const authStore = useAuthStore();
const clientStore = useClientStore();
const isCommercial = authStore.isCommercial();
const ownCommercial = authStore.logged?.email ?? "";

const requestLoading = ref(false);

const route = useRoute();
const router = useRouter();

const TITLE = "Cancelamento de Pedido";

// Filter options are derived straight from the loaded requests (like ClientList's
// banner options), so they are never empty when returning to this screen.
const commercialsFilterOptions = computed(() =>
  Array.from(
    new Set(
      requestStore.requests.map((r) => r.userEmail).filter((email): email is string => !!email),
    ),
  ),
);
const clients = computed(() => {
  const uniqueClients = new Map<number | string, Client>();
  requestStore.requests.forEach((r) => {
    if (r.client?.id && !uniqueClients.has(r.client.id)) {
      uniqueClients.set(r.client.id, r.client);
    }
  });

  const selected = filters.value["client.id"].value;
  const selectedIds = Array.isArray(selected) ? selected : [];
  for (const id of selectedIds) {
    const alreadyPresent = Array.from(uniqueClients.keys()).some(
      (existingId) => Number(existingId) === Number(id),
    );
    if (!alreadyPresent) {
      const cached = clientStore.clients.find((c) => Number(c.id) === Number(id));
      if (cached) {
        uniqueClients.set(cached.id, cached);
      }
    }
  }

  return Array.from(uniqueClients.values());
});
const brands = computed(() =>
  Array.from(new Set(requestStore.requests.map((r) => r.brand?.name ?? ""))).filter(
    (b) => b !== "",
  ),
);
const materials = computed(() => {
  const names = new Set<string>();
  requestStore.requests.forEach((r) => {
    materialNamesOf(r).forEach((m) => {
      if (m) names.add(m);
    });
  });
  return Array.from(names);
});

async function ensureSelectedClientsLoaded() {
  const selected = filters.value["client.id"].value;
  const ids = Array.isArray(selected) ? selected : [];
  await Promise.all(
    ids
      .map((id) => Number(id))
      .filter((id) => !isNaN(id) && id > 0)
      .map((id) => clientStore.getClient(id)),
  );
}

onMounted(async () => {
  await Promise.all([refreshRequests(), ensureSelectedClientsLoaded()]);
});

const selectedRequestId = ref<number>(0);
const selectedRequest = computed(() => {
  return requestStore.requests.find((r) => r.id === selectedRequestId.value) || new Request();
});

const summary = ref(false);

const states = statusItems;

const filters = ref<Record<string, { value: unknown; matchMode: string }>>({
  id: { value: null, matchMode: FilterMatchMode.STARTS_WITH },
  status: { value: null, matchMode: FilterMatchMode.IN },
  "client.id": { value: null, matchMode: FilterMatchMode.IN },
  userEmail: { value: null, matchMode: FilterMatchMode.IN },
  created: { value: null, matchMode: "between" },
  "brand.name": { value: null, matchMode: FilterMatchMode.IN },
  materialNames: { value: null, matchMode: "materialIn" },
});

// Initialize filters from the URL (?id=, ?status=, ?client=, ?commercial=, ?creationDate=, ?brand=, ?material=)
if (route.query.id) {
  filters.value.id.value = Array.isArray(route.query.id)
    ? Number(route.query.id[0])
    : Number(route.query.id);
}
if (route.query.status) {
  filters.value.status.value = ([route.query.status].flat() as string[]).filter((s) =>
    Object.values(Status).includes(s as Status),
  );
}
if (route.query.client) {
  filters.value["client.id"].value = ([route.query.client].flat() as string[]).map(Number);
}
if (route.query.commercial) {
  filters.value.userEmail.value = [route.query.commercial].flat() as string[];
}
if (route.query.creationDate) {
  const dates = ([route.query.creationDate].flat() as string[]).map((d) => new Date(d));
  if (dates.every((d) => !isNaN(d.getTime()))) {
    filters.value.created.value = dates;
  }
}
if (route.query.brand) {
  filters.value["brand.name"].value = [route.query.brand].flat() as string[];
}
if (route.query.material) {
  filters.value["materialNames"].value = [route.query.material].flat() as string[];
}

async function refreshRequests() {
  requestLoading.value = true;
  try {
    // Skips the backend call when the store already holds the requests.
    const response = await requestStore.getAllRequests();
    if (!response.success) {
      toast.add({
        severity: "error",
        summary: "Pedidos",
        detail: (response.content as string) || "Não foi possível carregar os pedidos",
        life: 10000,
      });
      console.error("Failed to retrieve requests:", response.content);
    }
  } finally {
    requestLoading.value = false;
  }
}

// Commercials may see every request, but can scope the table to their own history.
const ownRequestsOnly = computed(() => {
  const value = filters.value.userEmail.value;
  return (
    ownCommercial !== "" && Array.isArray(value) && value.length === 1 && value[0] === ownCommercial
  );
});

function toggleOwnRequests() {
  if (ownCommercial === "") {
    return;
  }

  filters.value.userEmail.value = ownRequestsOnly.value ? null : [ownCommercial];
}

function showSummary(item: Request) {
  selectedRequestId.value = item.id;
  summary.value = true;
}

function openDetails(item: Request) {
  router.push({ name: "request", params: { id: item.id } });
}

async function onWaybillChanged() {
  // Waybill create/cancel actions change the request server-side, so force a re-sync.
  await requestStore.getAllRequests(true);
}

async function cancelRequest() {
  const response = await requestStore.cancelRequest(selectedRequest.value.id);

  if (response.success) {
    toast.add({
      severity: "success",
      summary: TITLE,
      detail: "Pedido cancelado com sucesso",
      life: 10000,
    });

    // Refresh the cached plafond since cancelling refunds credits.
    await authStore.isLoggedIn(true);
  } else {
    toast.add({
      severity: "error",
      summary: TITLE,
      detail: "Ocorreu um erro ao cancelar o pedido",
      life: 10000,
    });
    console.error(response);
  }
}

function confirmCancel(request: Request) {
  selectedRequestId.value = request.id;

  confirm.require({
    message: `Tem a certeza que pretende cancelar o pedido ${selectedRequest.value.id} efetuado por ${selectedRequest.value.user ?? "Desconhecido"} para o cliente ${selectedRequest.value.client?.name ?? "Desconhecido"}?`,
    header: "Confirmar cancelamento de pedido",
    rejectProps: {
      label: "Abortar cancelamento",
      severity: "secondary",
      outline: true,
    },
    acceptProps: {
      label: "Confirmar cancelamento",
      severity: "danger",
    },
    accept: cancelRequest,
  });
}

// Map filter keys to the URL query params the parse block above expects.
const URL_KEYS: Record<string, string> = {
  id: "id",
  status: "status",
  "client.id": "client",
  userEmail: "commercial",
  created: "creationDate",
  "brand.name": "brand",
  materialNames: "material",
};

function updateFilterURL() {
  const query: LocationQueryRaw = {};

  for (const key in filters.value) {
    const filter = (filters.value as Record<string, { value: unknown; matchMode: string }>)[key];
    if (
      filter.value !== null &&
      filter.value !== "" &&
      (!Array.isArray(filter.value) || filter.value.length > 0)
    ) {
      if (key === "created" && Array.isArray(filter.value)) {
        // filter.value is an array of two Dates [startDate, endDate] — send ISO strings.
        query[URL_KEYS[key]] = (filter.value as Date[]).map((d) => d.toISOString());
      } else if (Array.isArray(filter.value)) {
        query[URL_KEYS[key]] = filter.value.map(String);
      } else {
        query[URL_KEYS[key]] = String(filter.value);
      }
    }
  }

  router.replace({ query: query });
}

watch(filters, () => updateFilterURL(), { deep: true });

function editRequest(item: Request) {
  router.push({ name: "order", query: { id: item.id } });
}
</script>

<style lang="scss" scoped>
.request-data-table {
  max-height: calc(100vh - 300px);
  display: flex;
  flex-direction: column;
}
</style>
