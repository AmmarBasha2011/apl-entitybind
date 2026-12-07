# مكتبة entitybind للغة APL

مكتبة entitybind للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `entitybind`.

## التثبيت

```
عمار مكتبة تحميل entitybind
```

أو من داخل مشروعك:

```apl
استورد entitybind
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `entitybind`، فلازم تكون متسطبة:

```
pip install entitybind
```

## الكلمات اللي بتضيفها

**243 عنصراً عربياً** (الدوال: 170، الثوابت: 73).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ينتيتيبيند_برودوكتس_ريسولف_أساس_ورل` | `entitybind.products.resolve_base_url` | دالة |
| `ينتيتيبيند_برودوكتس_ضرب` | `entitybind.products.Product` | دالة |
| `ينتيتيبيند_برودوكتس_ضرب_ابي_مسار` | `entitybind.products.Product.api_path` | دالة |
| `ينتيتيبيند_برودوكتس_ضرب_مكب_ورل` | `entitybind.products.Product.mcp_url` | دالة |
| `ينتيتيبيند_برودوكتس_ضرب_ناميد` | `entitybind.products.product_named` | دالة |
| `ينتيتيبيند_برودوكتس_نورماليز_أساس_ورل` | `entitybind.products.normalize_base_url` | دالة |
| `ينتيتيبيند_برودوكتس_هل_ساف_بروسير_ورل` | `entitybind.products.is_safe_browser_url` | دالة |
| `ينتيتيبيند_ديفيك_بارس_توكين` | `entitybind.device.parse_token` | دالة |
| `ينتيتيبيند_ديفيك_بدء_ديفيك_اوثوريزاتيون` | `entitybind.device.start_device_authorization` | دالة |
| `ينتيتيبيند_ديفيك_بول_فور_توكين` | `entitybind.device.poll_for_token` | دالة |
| `ينتيتيبيند_ديفيك_بيندينج_ستور` | `entitybind.device.PendingStore` | دالة |
| `ينتيتيبيند_ديفيك_بيندينج_ستور_احذف` | `entitybind.device.PendingStore.delete` | دالة |
| `ينتيتيبيند_ديفيك_بيندينج_ستور_بوت` | `entitybind.device.PendingStore.put` | دالة |
| `ينتيتيبيند_ديفيك_بيندينج_ستور_جلب` | `entitybind.device.PendingStore.get` | دالة |
| `ينتيتيبيند_ديفيك_توكين_جرانت` | `entitybind.device.TokenGrant` | دالة |
| `ينتيتيبيند_ديفيك_ديفيك_اوثوريزاتيون` | `entitybind.device.DeviceAuthorization` | دالة |
| `ينتيتيبيند_ديفيك_ديفيك_اوثوريزاتيون_بوبليك` | `entitybind.device.DeviceAuthorization.public` | دالة |
| `ينتيتيبيند_ديفيك_ريفريش_كريدينتيال` | `entitybind.device.refresh_credential` | دالة |
| `ينتيتيبيند_ديفيك_ريفوك_توكين` | `entitybind.device.revoke_token` | دالة |
| `ينتيتيبيند_ديفيك_ريفوك_مفتاح` | `entitybind.device.revoke_key` | دالة |
| `ينتيتيبيند_ديفيك_ريفوكاتيون` | `entitybind.device.Revocation` | دالة |
| `ينتيتيبيند_ديفيك_كريدينتيال_فروم_جرانت` | `entitybind.device.credential_from_grant` | دالة |
| `ينتيتيبيند_ديفيك_وث_مسار` | `entitybind.device.oauth_path` | دالة |
| `ينتيتيبيند_رونتيم_اوتبوت` | `entitybind.runtime.Output` | دالة |
| `ينتيتيبيند_رونتيم_اوتبوت_بيانات` | `entitybind.runtime.Output.data` | دالة |
| `ينتيتيبيند_رونتيم_اوتبوت_خطأ` | `entitybind.runtime.Output.error` | دالة |
| `ينتيتيبيند_رونتيم_اوتبوت_سطر` | `entitybind.runtime.Output.line` | دالة |
| `ينتيتيبيند_رونتيم_اوتبوت_فيلدس` | `entitybind.runtime.Output.fields` | دالة |
| `ينتيتيبيند_رونتيم_اوتبوت_معلومات` | `entitybind.runtime.Output.info` | دالة |
| `ينتيتيبيند_رونتيم_اوتبوت_يفينت` | `entitybind.runtime.Output.event` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم` | `entitybind.runtime.Runtime` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_افتح_بروسير` | `entitybind.runtime.Runtime.open_browser` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_سيستيم` | `entitybind.runtime.Runtime.system` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_شغّل_كوماند` | `entitybind.runtime.Runtime.run_command` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_كيرينج` | `entitybind.runtime.Runtime.keyring` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_كيرينج_لودير` | `entitybind.runtime.Runtime.keyring_loader` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_نو` | `entitybind.runtime.Runtime.now` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_نوم` | `entitybind.runtime.Runtime.sleep` | دالة |
| `ينتيتيبيند_رونتيم_رونتيم_وهيتش` | `entitybind.runtime.Runtime.which` | دالة |
| `ينتيتيبيند_رونتيم_شغّل_سوبروسيس` | `entitybind.runtime.run_subprocess` | دالة |
| `ينتيتيبيند_رونتيم_كوماند_نتيجة` | `entitybind.runtime.CommandResult` | دالة |
| `ينتيتيبيند_ريكوردس_اقرأ_نص` | `entitybind.records.read_text` | دالة |
| `ينتيتيبيند_ريكوردس_اوتو_مابينج` | `entitybind.records.auto_mapping` | دالة |
| `ينتيتيبيند_ريكوردس_بارس_مابينج` | `entitybind.records.parse_mapping` | دالة |
| `ينتيتيبيند_ريكوردس_حمّل_جسون_ريكوردس` | `entitybind.records.load_json_records` | دالة |
| `ينتيتيبيند_ريكوردس_حمّل_كسف` | `entitybind.records.load_csv` | دالة |
| `ينتيتيبيند_ريكوردس_رو_إلى_ريكورد` | `entitybind.records.row_to_record` | دالة |
| `ينتيتيبيند_ريكوردس_لوديد_ريكوردس` | `entitybind.records.LoadedRecords` | دالة |
| `ينتيتيبيند_ريكوردس_مقطّع` | `entitybind.records.chunked` | دالة |
| `ينتيتيبيند_ريكوردس_نوت_وتف_8` | `entitybind.records.not_utf8` | دالة |
| `ينتيتيبيند_ريكوردس_ونريدابل` | `entitybind.records.unreadable` | دالة |
| `ينتيتيبيند_ريكوردس_يملك_وك_ريسولوتيون_سكوب` | `entitybind.records.has_uk_resolution_scope` | دالة |
| `ينتيتيبيند_سوبميسيونس_سوبميسيون_ديجيست` | `entitybind.submissions.submission_digest` | دالة |
| `ينتيتيبيند_سوبميسيونس_سوبميسيون_ستور` | `entitybind.submissions.SubmissionStore` | دالة |
| `ينتيتيبيند_سوبميسيونس_سوبميسيون_ستور_احذف` | `entitybind.submissions.SubmissionStore.delete` | دالة |
| `ينتيتيبيند_سوبميسيونس_سوبميسيون_ستور_بوت` | `entitybind.submissions.SubmissionStore.put` | دالة |
| `ينتيتيبيند_سوبميسيونس_سوبميسيون_ستور_جلب` | `entitybind.submissions.SubmissionStore.get` | دالة |
| `ينتيتيبيند_سيتوب_تيليميتري_سيتوب_تيليميتري` | `entitybind.setup_telemetry.SetupTelemetry` | دالة |
| `ينتيتيبيند_سيتوب_تيليميتري_سيتوب_تيليميتري_فيلدس` | `entitybind.setup_telemetry.SetupTelemetry.fields` | دالة |
| `ينتيتيبيند_سيتوب_تيليميتري_سيتوب_تيليميتري_فيليد` | `entitybind.setup_telemetry.SetupTelemetry.failed` | دالة |
| `ينتيتيبيند_سيتوب_تيليميتري_سيتوب_تيليميتري_يميت` | `entitybind.setup_telemetry.SetupTelemetry.emit` | دالة |
| `ينتيتيبيند_سيتوب_تيليميتري_سيتوب_تيليميتري_ينتير` | `entitybind.setup_telemetry.SetupTelemetry.enter` | دالة |
| `ينتيتيبيند_سيتوب_تيليميتري_فيلور_كاتيجوري` | `entitybind.setup_telemetry.failure_category` | دالة |
| `ينتيتيبيند_فيليس_إعداد_دير` | `entitybind.files.config_dir` | دالة |
| `ينتيتيبيند_فيليس_اتوميك_اكتب` | `entitybind.files.atomic_write` | دالة |
| `ينتيتيبيند_فيليس_هل_نوافذ` | `entitybind.files.is_windows` | دالة |
| `ينتيتيبيند_فيليس_هوم_دير` | `entitybind.files.home_dir` | دالة |
| `ينتيتيبيند_فيليس_يكسيستينج_نمط` | `entitybind.files.existing_mode` | دالة |
| `ينتيتيبيند_فيليس_ينسور_بريفات_دير` | `entitybind.files.ensure_private_dir` | دالة |
| `ينتيتيبيند_كريدينتيالس_بارس_يسو` | `entitybind.credentials.parse_iso` | دالة |
| `ينتيتيبيند_كريدينتيالس_حمّل_سيستيم_كيرينج` | `entitybind.credentials.load_system_keyring` | دالة |
| `ينتيتيبيند_كريدينتيالس_ريسولف_كريدينتيال` | `entitybind.credentials.resolve_credential` | دالة |
| `ينتيتيبيند_كريدينتيالس_ريسولفيد_كريدينتيال` | `entitybind.credentials.ResolvedCredential` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال` | `entitybind.credentials.Credential` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_إلى_ملف_ريكورد` | `entitybind.credentials.Credential.to_file_record` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_بوبليك` | `entitybind.credentials.Credential.public` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور` | `entitybind.credentials.CredentialStore` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور_احذف` | `entitybind.credentials.CredentialStore.delete` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور_احذف_كل` | `entitybind.credentials.CredentialStore.delete_all` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور_اقرأ` | `entitybind.credentials.CredentialStore.read` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور_جلب` | `entitybind.credentials.CredentialStore.get` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور_حدّث_ميتاداتا` | `entitybind.credentials.CredentialStore.update_metadata` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور_ساف` | `entitybind.credentials.CredentialStore.save` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيال_ستور_ميتاداتا` | `entitybind.credentials.CredentialStore.metadata` | دالة |
| `ينتيتيبيند_كريدينتيالس_كريدينتيالس_مسار` | `entitybind.credentials.credentials_path` | دالة |
| `ينتيتيبيند_كريدينتيالس_كيرينج_ليك` | `entitybind.credentials.KeyringLike` | دالة |
| `ينتيتيبيند_كريدينتيالس_كيرينج_ليك_احذف_باسورد` | `entitybind.credentials.KeyringLike.delete_password` | دالة |
| `ينتيتيبيند_كريدينتيالس_كيرينج_ليك_جلب_باسورد` | `entitybind.credentials.KeyringLike.get_password` | دالة |
| `ينتيتيبيند_كريدينتيالس_كيرينج_ليك_ضبط_باسورد` | `entitybind.credentials.KeyringLike.set_password` | دالة |
| `ينتيتيبيند_كريدينتيالس_وتك_نو_يسو` | `entitybind.credentials.utc_now_iso` | دالة |
| `ينتيتيبيند_كلي_بويلد_بارسير` | `entitybind.cli.build_parser` | دالة |
| `ينتيتيبيند_كلي_لوكال_فيلور` | `entitybind.cli.local_failure` | دالة |
| `ينتيتيبيند_كلي_مين` | `entitybind.cli.main` | دالة |
| `ينتيتيبيند_كوماندس_ابي_انتظار_فور_جوب` | `entitybind.commands_api.wait_for_job` | دالة |
| `ينتيتيبيند_كوماندس_ابي_اوتكوميس_كسف` | `entitybind.commands_api.outcomes_csv` | دالة |
| `ينتيتيبيند_كوماندس_ابي_بارس_يكسبيري` | `entitybind.commands_api.parse_expiry` | دالة |
| `ينتيتيبيند_كوماندس_ابي_جوب_باثس` | `entitybind.commands_api.job_paths` | دالة |
| `ينتيتيبيند_كوماندس_ابي_ريكورد_فروم_ارجس` | `entitybind.commands_api.record_from_args` | دالة |
| `ينتيتيبيند_كوماندس_ابي_سيجمينت` | `entitybind.commands_api.segment` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_بيلينج_تشيكاوت` | `entitybind.commands_api.cmd_billing_checkout` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_بيلينج_ستاتوس` | `entitybind.commands_api.cmd_billing_status` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_جوبس_انتظار` | `entitybind.commands_api.cmd_jobs_wait` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_جوبس_جلب` | `entitybind.commands_api.cmd_jobs_get` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_جوبس_ريسولتس` | `entitybind.commands_api.cmd_jobs_results` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_جوبس_سوبميت` | `entitybind.commands_api.cmd_jobs_submit` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_جوبس_قائمة` | `entitybind.commands_api.cmd_jobs_list` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_جوبس_كانسيل` | `entitybind.commands_api.cmd_jobs_cancel` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_ديسكوفير` | `entitybind.commands_api.cmd_discover` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_ديسيسيونس_جلب` | `entitybind.commands_api.cmd_decisions_get` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_ريسولف` | `entitybind.commands_api.cmd_resolve` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_كوت` | `entitybind.commands_api.cmd_quote` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_مفاتيح_إنشاء` | `entitybind.commands_api.cmd_keys_create` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_مفاتيح_دوّر` | `entitybind.commands_api.cmd_keys_rotate` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_مفاتيح_ريفوك` | `entitybind.commands_api.cmd_keys_revoke` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_مفاتيح_قائمة` | `entitybind.commands_api.cmd_keys_list` | دالة |
| `ينتيتيبيند_كوماندس_ابي_كمد_وساج` | `entitybind.commands_api.cmd_usage` | دالة |
| `ينتيتيبيند_كوماندس_اوث_افتراضي_مفتاح_اسم` | `entitybind.commands_auth.default_key_name` | دالة |
| `ينتيتيبيند_كوماندس_اوث_ريكويستيد_سكوب` | `entitybind.commands_auth.requested_scope` | دالة |
| `ينتيتيبيند_كوماندس_اوث_كمد_لوجاوت` | `entitybind.commands_auth.cmd_logout` | دالة |
| `ينتيتيبيند_كوماندس_اوث_كمد_لوجين` | `entitybind.commands_auth.cmd_login` | دالة |
| `ينتيتيبيند_كوماندس_اوث_كمد_وهومي` | `entitybind.commands_auth.cmd_whoami` | دالة |
| `ينتيتيبيند_كوماندس_سيتوب_كمد_سيتوب` | `entitybind.commands_setup.cmd_setup` | دالة |
| `ينتيتيبيند_كوماندس_مكب_كمد_مكب_أضف` | `entitybind.commands_mcp.cmd_mcp_add` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست` | `entitybind.context.Context` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست_أساس_ورل` | `entitybind.context.Context.base_url` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست_اوثينتيكاتيد` | `entitybind.context.Context.authenticated` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست_ريسولف` | `entitybind.context.Context.resolve` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست_ستور` | `entitybind.context.Context.store` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست_ضرب` | `entitybind.context.Context.product` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست_كلينت` | `entitybind.context.Context.client` | دالة |
| `ينتيتيبيند_كونتيكست_كونتيكست_هتب_مهلة` | `entitybind.context.Context.http_timeout` | دالة |
| `ينتيتيبيند_مكب_بروب_فيريفي_مكب` | `entitybind.mcp_probe.verify_mcp` | دالة |
| `ينتيتيبيند_مكبكونفيج_بويلد_تارجيت` | `entitybind.mcpconfig.build_target` | دالة |
| `ينتيتيبيند_مكبكونفيج_تومل_عرض` | `entitybind.mcpconfig.toml_view` | دالة |
| `ينتيتيبيند_مكبكونفيج_تومل_مفتاح` | `entitybind.mcpconfig.toml_key` | دالة |
| `ينتيتيبيند_مكبكونفيج_تومل_نص` | `entitybind.mcpconfig.toml_string` | دالة |
| `ينتيتيبيند_مكبكونفيج_ريفوس_ينلين_مفتاح_ين_بروجيكت` | `entitybind.mcpconfig.refuse_inline_key_in_project` | دالة |
| `ينتيتيبيند_مكبكونفيج_شيل_كوماند` | `entitybind.mcpconfig.shell_command` | دالة |
| `ينتيتيبيند_مكبكونفيج_فاليدات_سيرفير_اسم` | `entitybind.mcpconfig.validate_server_name` | دالة |
| `ينتيتيبيند_مكبكونفيج_فسكود_وسير_مسار` | `entitybind.mcpconfig.vscode_user_path` | دالة |
| `ينتيتيبيند_مكبكونفيج_كوديكس_هوم` | `entitybind.mcpconfig.codex_home` | دالة |
| `ينتيتيبيند_مكبكونفيج_مكب_تارجيت` | `entitybind.mcpconfig.McpTarget` | دالة |
| `ينتيتيبيند_مكبكونفيج_مكب_تارجيت_دوكومينت` | `entitybind.mcpconfig.McpTarget.document` | دالة |
| `ينتيتيبيند_مكبكونفيج_ميرج_تومل` | `entitybind.mcpconfig.merge_toml` | دالة |
| `ينتيتيبيند_مكبكونفيج_ميرج_جسون` | `entitybind.mcpconfig.merge_json` | دالة |
| `ينتيتيبيند_مكبكونفيج_ميرج_نتيجة` | `entitybind.mcpconfig.MergeResult` | دالة |
| `ينتيتيبيند_هتب_إعادة_محاولة_بعد_ثوانٍ` | `entitybind.http.retry_after_seconds` | دالة |
| `ينتيتيبيند_هتب_ابي_ريسبونس` | `entitybind.http.ApiResponse` | دالة |
| `ينتيتيبيند_هتب_ابي_ريسبونس_هيدير` | `entitybind.http.ApiResponse.header` | دالة |
| `ينتيتيبيند_هتب_ابي_كلينت` | `entitybind.http.ApiClient` | دالة |
| `ينتيتيبيند_هتب_ابي_كلينت_أغلق` | `entitybind.http.ApiClient.close` | دالة |
| `ينتيتيبيند_هتب_ابي_كلينت_احذف` | `entitybind.http.ApiClient.delete` | دالة |
| `ينتيتيبيند_هتب_ابي_كلينت_بوست` | `entitybind.http.ApiClient.post` | دالة |
| `ينتيتيبيند_هتب_ابي_كلينت_جلب` | `entitybind.http.ApiClient.get` | دالة |
| `ينتيتيبيند_هتب_ابي_كلينت_ريكويست` | `entitybind.http.ApiClient.request` | دالة |
| `ينتيتيبيند_هتب_بارس_بودي` | `entitybind.http.parse_body` | دالة |
| `ينتيتيبيند_هتب_جديد_يديمبوتينسي_مفتاح` | `entitybind.http.new_idempotency_key` | دالة |
| `ينتيتيبيند_هتب_خطأ_فروم_ريسبونس` | `entitybind.http.error_from_response` | دالة |
| `ينتيتيبيند_يرورس_ابي_خطأ` | `entitybind.errors.ApiError` | دالة |
| `ينتيتيبيند_يرورس_ابي_خطأ_إلى_جسون` | `entitybind.errors.ApiError.to_json` | دالة |
| `ينتيتيبيند_يرورس_اوث_خطأ` | `entitybind.errors.AuthError` | دالة |
| `ينتيتيبيند_يرورس_بيندينج_خطأ` | `entitybind.errors.PendingError` | دالة |
| `ينتيتيبيند_يرورس_كلي_خطأ` | `entitybind.errors.CliError` | دالة |
| `ينتيتيبيند_يرورس_كلي_خطأ_إلى_جسون` | `entitybind.errors.CliError.to_json` | دالة |
| `ينتيتيبيند_يرورس_كونفليكت_خطأ` | `entitybind.errors.ConflictError` | دالة |
| `ينتيتيبيند_يرورس_نوت_فاوند_خطأ` | `entitybind.errors.NotFoundError` | دالة |
| `ينتيتيبيند_يرورس_نيتورك_خطأ` | `entitybind.errors.NetworkError` | دالة |
| `ينتيتيبيند_يرورس_هل_ينتيتليمينت_كود` | `entitybind.errors.is_entitlement_code` | دالة |
| `ينتيتيبيند_يرورس_وساج_خطأ` | `entitybind.errors.UsageError` | دالة |
| `ينتيتيبيند_يرورس_يكسيت_كود_فور_ستاتوس` | `entitybind.errors.exit_code_for_status` | دالة |
| `ينتيتيبيند_برودوكتس_ADMIN_KEY_ENV` | `entitybind.products.ADMIN_KEY_ENV` | ثابت |
| `ينتيتيبيند_برودوكتس_USER_AGENT` | `entitybind.products.USER_AGENT` | ثابت |
| `ينتيتيبيند_برودوكتس_كلينت_ID` | `entitybind.products.CLIENT_ID` | ثابت |
| `ينتيتيبيند_برودوكتس_كلينت_هيدير` | `entitybind.products.CLIENT_HEADER` | ثابت |
| `ينتيتيبيند_ديفيك_EXIT_سيرفير` | `entitybind.device.EXIT_SERVER` | ثابت |
| `ينتيتيبيند_ديفيك_MAX_ترانسينت_فيلوريس` | `entitybind.device.MAX_TRANSIENT_FAILURES` | ثابت |
| `ينتيتيبيند_ديفيك_SLOW_DOWN_STEP` | `entitybind.device.SLOW_DOWN_STEP` | ثابت |
| `ينتيتيبيند_ديفيك_افتراضي_ينتهي_IN` | `entitybind.device.DEFAULT_EXPIRES_IN` | ثابت |
| `ينتيتيبيند_ديفيك_افتراضي_ينتيرفال` | `entitybind.device.DEFAULT_INTERVAL` | ثابت |
| `ينتيتيبيند_ديفيك_بيندينج_FILE` | `entitybind.device.PENDING_FILE` | ثابت |
| `ينتيتيبيند_ديفيك_ديفيك_GRANT` | `entitybind.device.DEVICE_GRANT` | ثابت |
| `ينتيتيبيند_ديفيك_كلينت_ID` | `entitybind.device.CLIENT_ID` | ثابت |
| `ينتيتيبيند_رونتيم_سوبروسيس_مهلة` | `entitybind.runtime.SUBPROCESS_TIMEOUT` | ثابت |
| `ينتيتيبيند_ريكوردس_MAX_ريكوردس_PER_JOB` | `entitybind.records.MAX_RECORDS_PER_JOB` | ثابت |
| `ينتيتيبيند_ريكوردس_ادريس_بريفيكس` | `entitybind.records.ADDRESS_PREFIX` | ثابت |
| `ينتيتيبيند_ريكوردس_افتراضي_CHUNK_SIZE` | `entitybind.records.DEFAULT_CHUNK_SIZE` | ثابت |
| `ينتيتيبيند_سوبميسيونس_بيندينج_سوبميسيونس_FILE` | `entitybind.submissions.PENDING_SUBMISSIONS_FILE` | ثابت |
| `ينتيتيبيند_سوبميسيونس_ريسوم_نافذة_ثوانٍ` | `entitybind.submissions.RESUME_WINDOW_SECONDS` | ثابت |
| `ينتيتيبيند_سيتوب_تيليميتري_MAX_STATE_BYTES` | `entitybind.setup_telemetry.MAX_STATE_BYTES` | ثابت |
| `ينتيتيبيند_سيتوب_تيليميتري_MAX_كونتيكستس` | `entitybind.setup_telemetry.MAX_CONTEXTS` | ثابت |
| `ينتيتيبيند_سيتوب_تيليميتري_STATE_FILE` | `entitybind.setup_telemetry.STATE_FILE` | ثابت |
| `ينتيتيبيند_سيتوب_تيليميتري_كوليكتور_URL` | `entitybind.setup_telemetry.COLLECTOR_URL` | ثابت |
| `ينتيتيبيند_سيتوب_تيليميتري_محاولة_TTL_ثوانٍ` | `entitybind.setup_telemetry.ATTEMPT_TTL_SECONDS` | ثابت |
| `ينتيتيبيند_فيليس_POSIX` | `entitybind.files.POSIX` | ثابت |
| `ينتيتيبيند_كريدينتيالس_NO_كيرينج_ENV` | `entitybind.credentials.NO_KEYRING_ENV` | ثابت |
| `ينتيتيبيند_كريدينتيالس_POSIX` | `entitybind.credentials.POSIX` | ثابت |
| `ينتيتيبيند_كريدينتيالس_سيرفيك` | `entitybind.credentials.SERVICE` | ثابت |
| `ينتيتيبيند_كريدينتيالس_فورمات_فيرسيون` | `entitybind.credentials.FORMAT_VERSION` | ثابت |
| `ينتيتيبيند_كريدينتيالس_كريدينتيالس_FILE` | `entitybind.credentials.CREDENTIALS_FILE` | ثابت |
| `ينتيتيبيند_كريدينتيالس_كلينت_ID` | `entitybind.credentials.CLIENT_ID` | ثابت |
| `ينتيتيبيند_كلي_EXIT_CODE_HELP` | `entitybind.cli.EXIT_CODE_HELP` | ثابت |
| `ينتيتيبيند_كلي_افتراضي_CHUNK_SIZE` | `entitybind.cli.DEFAULT_CHUNK_SIZE` | ثابت |
| `ينتيتيبيند_كلي_ينفيرونمينت_HELP` | `entitybind.cli.ENVIRONMENT_HELP` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_ADMIN_KEY_ENV` | `entitybind.commands_api.ADMIN_KEY_ENV` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_EXIT_NOT_FOUND` | `entitybind.commands_api.EXIT_NOT_FOUND` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_EXIT_OK` | `entitybind.commands_api.EXIT_OK` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_EXIT_RATE_ليميتيد` | `entitybind.commands_api.EXIT_RATE_LIMITED` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_EXIT_سيرفير` | `entitybind.commands_api.EXIT_SERVER` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_EXIT_كونفليكت` | `entitybind.commands_api.EXIT_CONFLICT` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_MAX_KEY_ليفيتيم` | `entitybind.commands_api.MAX_KEY_LIFETIME` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_MIN_KEY_ليفيتيم` | `entitybind.commands_api.MIN_KEY_LIFETIME` | ثابت |
| `ينتيتيبيند_كوماندس_ابي_SYNC_ريسولف_مهلة` | `entitybind.commands_api.SYNC_RESOLVE_TIMEOUT` | ثابت |
| `ينتيتيبيند_كوماندس_اوث_EXIT_AUTH` | `entitybind.commands_auth.EXIT_AUTH` | ثابت |
| `ينتيتيبيند_كوماندس_اوث_EXIT_OK` | `entitybind.commands_auth.EXIT_OK` | ثابت |
| `ينتيتيبيند_كوماندس_اوث_افتراضي_CORE_SCOPE` | `entitybind.commands_auth.DEFAULT_CORE_SCOPE` | ثابت |
| `ينتيتيبيند_كوماندس_سيتوب_EXIT_OK` | `entitybind.commands_setup.EXIT_OK` | ثابت |
| `ينتيتيبيند_كوماندس_سيتوب_POSIX` | `entitybind.commands_setup.POSIX` | ثابت |
| `ينتيتيبيند_كوماندس_مكب_EXIT_OK` | `entitybind.commands_mcp.EXIT_OK` | ثابت |
| `ينتيتيبيند_كوماندس_مكب_EXIT_سيرفير` | `entitybind.commands_mcp.EXIT_SERVER` | ثابت |
| `ينتيتيبيند_كوماندس_مكب_POSIX` | `entitybind.commands_mcp.POSIX` | ثابت |
| `ينتيتيبيند_كونتيكست_افتراضي_MAX_ريتريس` | `entitybind.context.DEFAULT_MAX_RETRIES` | ثابت |
| `ينتيتيبيند_كونتيكست_افتراضي_مهلة` | `entitybind.context.DEFAULT_TIMEOUT` | ثابت |
| `ينتيتيبيند_كونتيكست_ريفريش_مارجين_ثوانٍ` | `entitybind.context.REFRESH_MARGIN_SECONDS` | ثابت |
| `ينتيتيبيند_مكب_بروب_MAX_PAGES` | `entitybind.mcp_probe.MAX_PAGES` | ثابت |
| `ينتيتيبيند_مكب_بروب_MAX_ريسبونس_BYTES` | `entitybind.mcp_probe.MAX_RESPONSE_BYTES` | ثابت |
| `ينتيتيبيند_مكب_بروب_USER_AGENT` | `entitybind.mcp_probe.USER_AGENT` | ثابت |
| `ينتيتيبيند_مكب_بروب_بروتوكول_فيرسيون` | `entitybind.mcp_probe.PROTOCOL_VERSION` | ثابت |
| `ينتيتيبيند_مكب_بروب_كلينت_هيدير` | `entitybind.mcp_probe.CLIENT_HEADER` | ثابت |
| `ينتيتيبيند_مكبكونفيج_اوثوريزاتيون` | `entitybind.mcpconfig.AUTHORIZATION` | ثابت |
| `ينتيتيبيند_هتب_MAX_RETRY_WAIT` | `entitybind.http.MAX_RETRY_WAIT` | ثابت |
| `ينتيتيبيند_هتب_USER_AGENT` | `entitybind.http.USER_AGENT` | ثابت |
| `ينتيتيبيند_هتب_افتراضي_MAX_ريتريس` | `entitybind.http.DEFAULT_MAX_RETRIES` | ثابت |
| `ينتيتيبيند_هتب_افتراضي_مهلة` | `entitybind.http.DEFAULT_TIMEOUT` | ثابت |
| `ينتيتيبيند_هتب_كلينت_هيدير` | `entitybind.http.CLIENT_HEADER` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_AUTH` | `entitybind.errors.EXIT_AUTH` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_NOT_FOUND` | `entitybind.errors.EXIT_NOT_FOUND` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_OK` | `entitybind.errors.EXIT_OK` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_RATE_ليميتيد` | `entitybind.errors.EXIT_RATE_LIMITED` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_USAGE` | `entitybind.errors.EXIT_USAGE` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_بيمينت` | `entitybind.errors.EXIT_PAYMENT` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_بيندينج` | `entitybind.errors.EXIT_PENDING` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_سيرفير` | `entitybind.errors.EXIT_SERVER` | ثابت |
| `ينتيتيبيند_يرورس_EXIT_كونفليكت` | `entitybind.errors.EXIT_CONFLICT` | ثابت |
