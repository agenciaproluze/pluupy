# Matriz de permissões
Modelo inicial sujeito à aprovação. Negar por padrão; menor privilégio; autorização no servidor; separar papéis do restaurante e PLUUPY.
Papéis conceituais: `restaurant_owner`, `restaurant_manager`, `restaurant_operator`, `restaurant_catalog_manager`, `pluupy_support`, `pluupy_admin`, `consumer`.
Proprietário administra o próprio restaurante; gestor recebe permissões delegadas; operador trabalha pedidos; gestor de catálogo altera cardápio se autorizado; suporte PLUUPY não tem acesso amplo por padrão; admin PLUUPY usa papel interno e auditoria. Consumidor vê loja pública e somente seu acompanhamento por token seguro.
Não confiar em papel enviado pelo frontend. Verificar vínculo ativo, tenant, recurso e ação. Revogar acesso quando vínculo for removido. Definir permissões finais, MFA e acesso excepcional de suporte.
