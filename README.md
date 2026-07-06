# chatgpt-your-file
Add a new SQL migration
Create migration file.

npx supabase migration new documents
Enable pgvector and pg_net extensions.

We'll use pg_net later to send HTTP requests to our edge functions.

create extension if not exists pg_net with schema extensions;
create extension if not exists vector with schema extensions;
Create documents table.

create table documents (
  id bigint primary key generated always as identity,
  name text not null,
  storage_object_id uuid not null references storage.objects (id),
  created_by uuid not null references auth.users (id) default auth.uid(),
  created_at timestamp with time zone not null default now()
);
We'll also create a view documents_with_storage_path that provides easy access to the storage object path.

create view documents_with_storage_path
with (security_invoker=true)
as
  select documents.*, storage.objects.name as storage_object_path
  from documents
  join storage.objects
    on storage.objects.id = documents.storage_object_id;
Create document_sections table.

create table document_sections (
  id bigint primary key generated always as identity,
  document_id bigint not null references documents (id),
  content text not null,
  embedding vector (384)
);
Note: Since the video was published, on delete cascade was added as a new migration so that the lifecycle of document_sections is tied to their respective document.

alter table document_sections
drop constraint document_sections_document_id_fkey,
add constraint document_sections_document_id_fkey
  foreign key (document_id)
  references documents(id)
  on delete cascade;
Add HNSW index.

Unlike IVFFlat indexes, HNSW indexes can be create immediately on an empty table.

create index on document_sections using hnsw (embedding vector_ip_ops);
