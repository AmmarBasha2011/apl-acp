# مكتبة acp للغة APL

كلمات عربية للغة APL تلف acp, acp.agent, acp.agent.connection, acp.agent.router, acp.client, acp.client.connection, acp.client.router, acp.connection, acp.contrib, acp.contrib.permissions, acp.contrib.session_state, acp.contrib.tool_calls, acp.core, acp.exceptions, acp.helpers, acp.interfaces, acp.meta, acp.router, acp.schema, acp.stdio, acp.task, acp.task.dispatcher, acp.task.queue, acp.task.sender, acp.task.state, acp.task.supervisor, acp.telemetry, acp.transports, acp.utils.

## التثبيت

```
عمار مكتبة تحميل acp
```

أو من داخل مشروعك:

```apl
استورد acp
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها acp، acp.agent، acp.agent.connection، acp.agent.router، acp.client، acp.client.connection، acp.client.router، acp.connection، acp.contrib، acp.contrib.permissions، acp.contrib.session_state، acp.contrib.tool_calls، acp.core، acp.exceptions، acp.helpers، acp.interfaces، acp.meta، acp.router، acp.schema، acp.stdio، acp.task، acp.task.dispatcher، acp.task.queue، acp.task.sender، acp.task.state، acp.task.supervisor، acp.telemetry، acp.transports، acp.utils، فلازم تكون متسطبة:

```
pip install acp acp.agent acp.agent.connection acp.agent.router acp.client acp.client.connection acp.client.router acp.connection acp.contrib acp.contrib.permissions acp.contrib.session_state acp.contrib.tool_calls acp.core acp.exceptions acp.helpers acp.interfaces acp.meta acp.router acp.schema acp.stdio acp.task acp.task.dispatcher acp.task.queue acp.task.sender acp.task.state acp.task.supervisor acp.telemetry acp.transports acp.utils
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `HTTP_رأس` | `acp.schema.HttpHeader` | دالة |
| `MCP_خادم_HTTP` | `acp.schema.McpServerHttp` | دالة |
| `MCP_خادم_sse` | `acp.schema.McpServerSse` | دالة |
| `MCP_قدرات` | `acp.schema.McpCapabilities` | دالة |
| `أداة_نداء` | `acp.schema.ToolCall` | دالة |
| `أداة_نداء_تتبّع` | `acp.contrib.ToolCallTracker` | دالة |
| `أداة_نداء_عرض` | `acp.contrib.ToolCallView` | دالة |
| `أدوات_إلى_جمل_حالة` | `acp.utils.to_camel_case` | دالة |
| `أدوات_اطلب_اختياري_نموذج` | `acp.utils.request_optional_model` | دالة |
| `أدوات_اطلب_نموذج` | `acp.utils.request_model` | دالة |
| `أدوات_اطلب_نموذج_من_قاموس` | `acp.utils.request_model_from_dict` | دالة |
| `أدوات_تحقق_نموذج` | `acp.utils.validate_model` | دالة |
| `أدوات_متوافق_صنف` | `acp.utils.compatible_class` | دالة |
| `أدوات_معامل_نماذج` | `acp.utils.param_models` | دالة |
| `أدوات_معامل_نموذج` | `acp.utils.param_model` | دالة |
| `أدوات_نبّه_نموذج` | `acp.utils.notify_model` | دالة |
| `أدوات_نموذج_إلى_وسائط_مفتاحية` | `acp.utils.model_to_kwargs` | دالة |
| `أدوات_وحّد_نتيجة` | `acp.utils.normalize_result` | دالة |
| `ألغِ_اطلب_إشعار` | `acp.schema.CancelRequestNotification` | دالة |
| `إدخال_قياسي_غير_متزامن_مكرّر` | `acp.stdio.AsyncIterator` | دالة |
| `بناء_عميل_موجّه_2` | `acp.client.router.build_client_router` | دالة |
| `بناء_وكيل_موجّه_2` | `acp.agent.router.build_agent_router` | دالة |
| `بيئة_متغير_تصديق_دالة` | `acp.schema.EnvVarAuthMethod` | دالة |
| `تأكد_قاموس` | `acp.utils.ensure_dict` | دالة |
| `تحقق_اختياري_نموذج` | `acp.utils.validate_optional_model` | دالة |
| `تحقق_نموذج_من_قاموس` | `acp.utils.validate_model_from_dict` | دالة |
| `تحويل_تسلسل_معاملات` | `acp.utils.serialize_params` | دالة |
| `تدفق_حدث` | `acp.connection.StreamEvent` | دالة |
| `تصديق_بيئة_متغير` | `acp.schema.AuthEnvVar` | دالة |
| `تصديق_دالة_بيئة_متغير` | `acp.schema.AuthMethodEnvVar` | دالة |
| `تصديق_دالة_طرفية` | `acp.schema.AuthMethodTerminal` | دالة |
| `تصديق_دالة_وكيل` | `acp.schema.AuthMethodAgent` | دالة |
| `تصديق_قدرات` | `acp.schema.AuthCapabilities` | دالة |
| `جلسة_إشعار_عدم_تطابق_خطأ` | `acp.contrib.session_state.SessionNotificationMismatchError` | دالة |
| `جلسة_إعداد_اختر` | `acp.schema.SessionConfigSelect` | دالة |
| `جلسة_إعداد_اختر_خيار` | `acp.schema.SessionConfigSelectOption` | دالة |
| `جلسة_إعداد_اختر_مجموعة` | `acp.schema.SessionConfigSelectGroup` | دالة |
| `جلسة_إعداد_خيار_اختر` | `acp.schema.SessionConfigOptionSelect` | دالة |
| `جلسة_إغلاق_قدرات` | `acp.schema.SessionCloseCapabilities` | دالة |
| `جلسة_استئناف_قدرات` | `acp.schema.SessionResumeCapabilities` | دالة |
| `جلسة_تفرّع_قدرات` | `acp.schema.SessionForkCapabilities` | دالة |
| `جلسة_قائمة_قدرات` | `acp.schema.SessionListCapabilities` | دالة |
| `جلسة_قدرات` | `acp.schema.SessionCapabilities` | دالة |
| `جلسة_لقطة` | `acp.contrib.SessionSnapshot` | دالة |
| `جلسة_لقطة_غير_متاح_خطأ` | `acp.contrib.session_state.SessionSnapshotUnavailableError` | دالة |
| `جلسة_معلومة` | `acp.schema.SessionInfo` | دالة |
| `جلسة_نموذج_حالة` | `acp.schema.SessionModelState` | دالة |
| `جلسة_وضع` | `acp.schema.SessionMode` | دالة |
| `جلسة_وضع_حالة` | `acp.schema.SessionModeState` | دالة |
| `جيسون_إجراء_عن_بعد` | `acp.schema.Jsonrpc` | دالة |
| `حدّث_حالي_وضع` | `acp.helpers.update_current_mode` | دالة |
| `حدّث_متاح_أوامر` | `acp.helpers.update_available_commands` | دالة |
| `رسالة_موجّه_2` | `acp.router.MessageRouter` | دالة |
| `صوت_محتوى` | `acp.schema.AudioContent` | دالة |
| `صورة_محتوى` | `acp.schema.ImageContent` | دالة |
| `طرفية` | `acp.schema.Terminal` | دالة |
| `طرفية_اخرج_حالة` | `acp.schema.TerminalExitStatus` | دالة |
| `طرفية_تصديق_دالة` | `acp.schema.TerminalAuthMethod` | دالة |
| `عميل_إشعار` | `acp.schema.ClientNotification` | دالة |
| `عميل_استجابة` | `acp.schema.ClientResponse` | دالة |
| `عميل_استجابة_رسالة` | `acp.schema.ClientResponseMessage` | دالة |
| `عميل_اطلب_3` | `acp.schema.ClientRequest` | دالة |
| `عميل_خطأ_رسالة` | `acp.schema.ClientErrorMessage` | دالة |
| `غير_مهيكل_أمر_إدخال` | `acp.schema.UnstructuredCommandInput` | دالة |
| `متاح_أمر_إدخال` | `acp.schema.AvailableCommandInput` | دالة |
| `محتوى_جزء` | `acp.schema.ContentChunk` | دالة |
| `مخطط_HTTP_MCP_خادم` | `acp.schema.HttpMcpServer` | دالة |
| `مخطط_MCP_خادم_إدخال_قياسي` | `acp.schema.McpServerStdio` | دالة |
| `مخطط_sse_MCP_خادم` | `acp.schema.SseMcpServer` | دالة |
| `مخطط_أداة_نداء_ابدأ` | `acp.schema.ToolCallStart` | دالة |
| `مخطط_أداة_نداء_تقدم` | `acp.schema.ToolCallProgress` | دالة |
| `مخطط_أداة_نداء_حدّث` | `acp.schema.ToolCallUpdate` | دالة |
| `مخطط_أداة_نداء_موضع` | `acp.schema.ToolCallLocation` | دالة |
| `مخطط_إعداد_خيار_حدّث` | `acp.schema.ConfigOptionUpdate` | دالة |
| `مخطط_إغلاق_جلسة_استجابة` | `acp.schema.CloseSessionResponse` | دالة |
| `مخطط_إغلاق_جلسة_اطلب` | `acp.schema.CloseSessionRequest` | دالة |
| `مخطط_استئناف_جلسة_استجابة` | `acp.schema.ResumeSessionResponse` | دالة |
| `مخطط_استئناف_جلسة_اطلب` | `acp.schema.ResumeSessionRequest` | دالة |
| `مخطط_استخدام` | `acp.schema.Usage` | دالة |
| `مخطط_استخدام_حدّث` | `acp.schema.UsageUpdate` | دالة |
| `مخطط_بيئة_متغير` | `acp.schema.EnvVariable` | دالة |
| `مخطط_تعليقات` | `acp.schema.Annotations` | دالة |
| `مخطط_تفرّع_جلسة_استجابة` | `acp.schema.ForkSessionResponse` | دالة |
| `مخطط_تفرّع_جلسة_اطلب` | `acp.schema.ForkSessionRequest` | دالة |
| `مخطط_تنفيذ` | `acp.schema.Implementation` | دالة |
| `مخطط_جلسة_معلومة_حدّث` | `acp.schema.SessionInfoUpdate` | دالة |
| `مخطط_حالي_وضع_حدّث` | `acp.schema.CurrentModeUpdate` | دالة |
| `مخطط_خطأ_2` | `acp.schema.Error` | دالة |
| `مخطط_صوت_محتوى_احجب` | `acp.schema.AudioContentBlock` | دالة |
| `مخطط_صورة_محتوى_احجب` | `acp.schema.ImageContentBlock` | دالة |
| `مخطط_طرفية_أداة_نداء_محتوى` | `acp.schema.TerminalToolCallContent` | دالة |
| `مخطط_عميل_قدرات` | `acp.schema.ClientCapabilities` | دالة |
| `مخطط_فرق` | `acp.schema.Diff` | دالة |
| `مخطط_قائمة_جلسات_استجابة` | `acp.schema.ListSessionsResponse` | دالة |
| `مخطط_قائمة_جلسات_اطلب` | `acp.schema.ListSessionsRequest` | دالة |
| `مخطط_قاعدة_نموذج` | `acp.schema.BaseModel` | دالة |
| `مخطط_كتلة_بيانات_مورد_محتويات` | `acp.schema.BlobResourceContents` | دالة |
| `مخطط_متاح_أمر` | `acp.schema.AvailableCommand` | دالة |
| `مخطط_متاح_أوامر_حدّث` | `acp.schema.AvailableCommandsUpdate` | دالة |
| `مخطط_محتوى` | `acp.schema.Content` | دالة |
| `مخطط_محتوى_أداة_نداء_محتوى` | `acp.schema.ContentToolCallContent` | دالة |
| `مخطط_مستخدم_رسالة_جزء` | `acp.schema.UserMessageChunk` | دالة |
| `مخطط_مضمّن_مورد_محتوى_احجب` | `acp.schema.EmbeddedResourceContentBlock` | دالة |
| `مخطط_ملف_تحرير_أداة_نداء_محتوى` | `acp.schema.FileEditToolCallContent` | دالة |
| `مخطط_مورد_محتوى_احجب` | `acp.schema.ResourceContentBlock` | دالة |
| `مخطط_نص_محتوى_احجب` | `acp.schema.TextContentBlock` | دالة |
| `مخطط_نص_مورد_محتويات` | `acp.schema.TextResourceContents` | دالة |
| `مخطط_وكيل_رسالة_جزء` | `acp.schema.AgentMessageChunk` | دالة |
| `مدى_سياق_2` | `acp.telemetry.span_context` | دالة |
| `مضمّن_مورد` | `acp.schema.EmbeddedResource` | دالة |
| `مطالبة_قدرات` | `acp.schema.PromptCapabilities` | دالة |
| `ملف_نظام_قدرات` | `acp.schema.FileSystemCapabilities` | دالة |
| `مهمة_افتراضي_رسالة_موجّه` | `acp.task.DefaultMessageDispatcher` | دالة |
| `مهمة_رسالة_حالة_اخزن` | `acp.task.MessageStateStore` | دالة |
| `مهمة_رسالة_طابور` | `acp.task.MessageQueue` | دالة |
| `مهمة_رسالة_موجّه` | `acp.task.MessageDispatcher` | دالة |
| `مهمة_رسالة_مُرسِل` | `acp.task.MessageSender` | دالة |
| `مهمة_في_ذاكرة_رسالة_حالة_اخزن` | `acp.task.InMemoryMessageStateStore` | دالة |
| `مهمة_في_ذاكرة_رسالة_طابور` | `acp.task.InMemoryMessageQueue` | دالة |
| `موجّه_قابل_للانتظار` | `acp.router.Awaitable` | دالة |
| `موجّه_مسار` | `acp.router.Route` | دالة |
| `مورد_وصلة` | `acp.schema.ResourceLink` | دالة |
| `مُتتبَّع_أداة_نداء_عرض` | `acp.contrib.TrackedToolCallView` | دالة |
| `ناقص_أداة_نداء_خطأ` | `acp.contrib.permissions.MissingToolCallError` | دالة |
| `نص_محتوى` | `acp.schema.TextContent` | دالة |
| `نموذج_معلومة` | `acp.schema.ModelInfo` | دالة |
| `نواة_اتصال` | `acp.core.Connection` | دالة |
| `نواة_عميل_جانب_اتصال` | `acp.core.ClientSideConnection` | دالة |
| `نواة_وكيل_جانب_اتصال` | `acp.core.AgentSideConnection` | دالة |
| `وارد_رسالة` | `acp.task.state.IncomingMessage` | دالة |
| `وكيل_إشعار` | `acp.schema.AgentNotification` | دالة |
| `وكيل_استجابة` | `acp.schema.AgentResponse` | دالة |
| `وكيل_استجابة_رسالة` | `acp.schema.AgentResponseMessage` | دالة |
| `وكيل_اطلب` | `acp.schema.AgentRequest` | دالة |
| `وكيل_خطأ_رسالة` | `acp.schema.AgentErrorMessage` | دالة |
| `وكيل_قدرات` | `acp.schema.AgentCapabilities` | دالة |
| `أداة_نداء_تتبّع_أداة_نداء_نموذج` | `acp.contrib.ToolCallTracker.tool_call_model` | دالة/خاصية |
| `أداة_نداء_تتبّع_أضف_ذيلياً_تدفق_نص` | `acp.contrib.ToolCallTracker.append_stream_text` | دالة/خاصية |
| `أداة_نداء_تتبّع_ابدأ` | `acp.contrib.ToolCallTracker.start` | دالة/خاصية |
| `أداة_نداء_تتبّع_تقدم` | `acp.contrib.ToolCallTracker.progress` | دالة/خاصية |
| `أداة_نداء_تتبّع_عرض` | `acp.contrib.ToolCallTracker.view` | دالة/خاصية |
| `اطلب_خطأ_غير_صالح_اطلب` | `acp.RequestError.invalid_request` | دالة/خاصية |
| `اطلب_خطأ_غير_صالح_معاملات` | `acp.RequestError.invalid_params` | دالة/خاصية |
| `رسالة_طابور_مهمة_تم_2` | `acp.task.MessageQueue.task_done` | دالة/خاصية |
| `رسالة_موجّه_أضف_مسار_2` | `acp.router.MessageRouter.add_route` | دالة/خاصية |
| `رسالة_موجّه_مسار_إشعار_2` | `acp.router.MessageRouter.route_notification` | دالة/خاصية |
| `رسالة_موجّه_مسار_اطلب_2` | `acp.router.MessageRouter.route_request` | دالة/خاصية |
| `رسالة_موجّه_معالجة_امتداد_إشعار_2` | `acp.router.MessageRouter.handle_extension_notification` | دالة/خاصية |
| `رسالة_موجّه_معالجة_امتداد_اطلب_2` | `acp.router.MessageRouter.handle_extension_request` | دالة/خاصية |
| `في_ذاكرة_رسالة_طابور_مهمة_تم_2` | `acp.task.InMemoryMessageQueue.task_done` | دالة/خاصية |
| `مهمة_افتراضي_رسالة_موجّه_أوقف` | `acp.task.DefaultMessageDispatcher.stop` | دالة/خاصية |
| `مهمة_افتراضي_رسالة_موجّه_ابدأ` | `acp.task.DefaultMessageDispatcher.start` | دالة/خاصية |
| `مهمة_رسالة_حالة_اخزن_افشل_وارد` | `acp.task.MessageStateStore.fail_incoming` | دالة/خاصية |
| `مهمة_رسالة_حالة_اخزن_اكتمال_وارد` | `acp.task.MessageStateStore.complete_incoming` | دالة/خاصية |
| `مهمة_رسالة_حالة_اخزن_بداية_وارد` | `acp.task.MessageStateStore.begin_incoming` | دالة/خاصية |
| `مهمة_رسالة_طابور_إغلاق` | `acp.task.MessageQueue.close` | دالة/خاصية |
| `مهمة_رسالة_طابور_اربط` | `acp.task.MessageQueue.join` | دالة/خاصية |
| `مهمة_رسالة_موجّه_أوقف` | `acp.task.MessageDispatcher.stop` | دالة/خاصية |
| `مهمة_رسالة_موجّه_ابدأ` | `acp.task.MessageDispatcher.start` | دالة/خاصية |
| `مهمة_رسالة_مُرسِل_أرسل` | `acp.task.MessageSender.send` | دالة/خاصية |
| `مهمة_رسالة_مُرسِل_إغلاق` | `acp.task.MessageSender.close` | دالة/خاصية |
| `مهمة_في_ذاكرة_رسالة_حالة_اخزن_افشل_وارد` | `acp.task.InMemoryMessageStateStore.fail_incoming` | دالة/خاصية |
| `مهمة_في_ذاكرة_رسالة_حالة_اخزن_اكتمال_وارد` | `acp.task.InMemoryMessageStateStore.complete_incoming` | دالة/خاصية |
| `مهمة_في_ذاكرة_رسالة_حالة_اخزن_بداية_وارد` | `acp.task.InMemoryMessageStateStore.begin_incoming` | دالة/خاصية |
| `مهمة_في_ذاكرة_رسالة_طابور_إغلاق` | `acp.task.InMemoryMessageQueue.close` | دالة/خاصية |
| `مهمة_في_ذاكرة_رسالة_طابور_اربط` | `acp.task.InMemoryMessageQueue.join` | دالة/خاصية |
| `موجّه_مسار_معالجة` | `acp.router.Route.handle` | دالة/خاصية |
| `نواة_اتصال_أرسل_إشعار` | `acp.core.Connection.send_notification` | دالة/خاصية |
| `نواة_اتصال_أرسل_اطلب` | `acp.core.Connection.send_request` | دالة/خاصية |
| `نواة_اتصال_إغلاق` | `acp.core.Connection.close` | دالة/خاصية |
| `نواة_اتصال_رئيسي_حلقة` | `acp.core.Connection.main_loop` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_ألغِ` | `acp.core.ClientSideConnection.cancel` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_إغلاق` | `acp.core.ClientSideConnection.close` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_إغلاق_جلسة` | `acp.core.ClientSideConnection.closeSession` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_إغلاق_جلسة_2` | `acp.core.ClientSideConnection.close_session` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_استئناف_جلسة` | `acp.core.ClientSideConnection.resumeSession` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_استئناف_جلسة_2` | `acp.core.ClientSideConnection.resume_session` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_امتداد_إشعار` | `acp.core.ClientSideConnection.ext_notification` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_امتداد_دالة` | `acp.core.ClientSideConnection.ext_method` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_تشغيل_اتصل` | `acp.core.ClientSideConnection.on_connect` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_تفرّع_جلسة` | `acp.core.ClientSideConnection.forkSession` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_تفرّع_جلسة_2` | `acp.core.ClientSideConnection.fork_session` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_تهيئة` | `acp.core.ClientSideConnection.initialize` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_جديد_جلسة` | `acp.core.ClientSideConnection.newSession` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_جديد_جلسة_2` | `acp.core.ClientSideConnection.new_session` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_حمّل_جلسة` | `acp.core.ClientSideConnection.loadSession` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_حمّل_جلسة_2` | `acp.core.ClientSideConnection.load_session` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_عيّن_إعداد_خيار` | `acp.core.ClientSideConnection.setConfigOption` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_عيّن_إعداد_خيار_2` | `acp.core.ClientSideConnection.set_config_option` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_عيّن_جلسة_نموذج` | `acp.core.ClientSideConnection.setSessionModel` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_عيّن_جلسة_نموذج_2` | `acp.core.ClientSideConnection.set_session_model` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_عيّن_جلسة_وضع` | `acp.core.ClientSideConnection.setSessionMode` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_عيّن_جلسة_وضع_2` | `acp.core.ClientSideConnection.set_session_mode` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_قائمة_جلسات` | `acp.core.ClientSideConnection.listSessions` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_قائمة_جلسات_2` | `acp.core.ClientSideConnection.list_sessions` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_مصادقة` | `acp.core.ClientSideConnection.authenticate` | دالة/خاصية |
| `نواة_عميل_جانب_اتصال_مطالبة` | `acp.core.ClientSideConnection.prompt` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_إغلاق` | `acp.core.AgentSideConnection.close` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_إفلات_طرفية` | `acp.core.AgentSideConnection.releaseTerminal` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_إفلات_طرفية_2` | `acp.core.AgentSideConnection.release_terminal` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_إنشاء_طرفية` | `acp.core.AgentSideConnection.createTerminal` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_إنشاء_طرفية_2` | `acp.core.AgentSideConnection.create_terminal` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_استمع` | `acp.core.AgentSideConnection.listen` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_اقتل_طرفية` | `acp.core.AgentSideConnection.killTerminal` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_اقتل_طرفية_2` | `acp.core.AgentSideConnection.kill_terminal` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_امتداد_إشعار` | `acp.core.AgentSideConnection.ext_notification` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_امتداد_دالة` | `acp.core.AgentSideConnection.ext_method` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_انتظر_لأجل_طرفية_اخرج` | `acp.core.AgentSideConnection.waitForTerminalExit` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_انتظر_لأجل_طرفية_اخرج_2` | `acp.core.AgentSideConnection.wait_for_terminal_exit` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_تشغيل_اتصل` | `acp.core.AgentSideConnection.on_connect` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_جلسة_حدّث` | `acp.core.AgentSideConnection.sessionUpdate` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_جلسة_حدّث_2` | `acp.core.AgentSideConnection.session_update` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_طرفية_إخراج` | `acp.core.AgentSideConnection.terminalOutput` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_طرفية_إخراج_2` | `acp.core.AgentSideConnection.terminal_output` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_قراءة_نص_ملف` | `acp.core.AgentSideConnection.readTextFile` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_قراءة_نص_ملف_2` | `acp.core.AgentSideConnection.read_text_file` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_كتابة_نص_ملف` | `acp.core.AgentSideConnection.writeTextFile` | دالة/خاصية |
| `نواة_وكيل_جانب_اتصال_كتابة_نص_ملف_2` | `acp.core.AgentSideConnection.write_text_file` | دالة/خاصية |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `acp_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

PSF-2.0. المكتبة دي مكتوبة لـ APL، وAPL نفسها مبنية على Python ومرخّصة بنفس رخصة Python.
