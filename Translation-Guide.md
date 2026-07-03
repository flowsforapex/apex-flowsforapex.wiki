### Adding a New Language

The process for adding a new language is that the Flows for APEX development team need to do a little work to set up the language, then we machine translate all of the strings, and send them to a native speaker for proof checking / editing, before building them into the product.

Required proofing effort is somewhere between 1-3 person days for a major language, being defined as one that Oracle translates most products into & therefore having a high quality MT output.  If it is a less used language, it might take longer.

If you contribute translation / proofing to a language, we would like you to also contribute to providing the updates for future releases, or finding someone in your local community who can do so for us.

In the first instance, please contact Niels de Bruijn (HyPlus), Louis Moreaux (Talan) or Richard Allen (Flowquest).

#### Detailed Process for Adding a Language

The translation process requires to translate:
- the Engine App (XLIFF standard APEX)
- the BPMN modeler (JSON file)
- the F4A engine messages (table flow_messages)

##### Adding a new language to the Engine App
- Under Shared Components \ Translate Application, Define the new language
- Seed 
- Export XLIFF
- In the translation tool, create the new language in the LOV

![image](https://user-images.githubusercontent.com/42840524/232911350-056b8c60-99d0-45c5-b539-5e4e9525e15b.png)
- If necessary create the new F4A version

![image](https://user-images.githubusercontent.com/42840524/232911587-2b101e42-8c86-498e-94b5-9ca6c80beaa1.png)
- In the app click on the Files button

![image](https://user-images.githubusercontent.com/42840524/232911701-1c40c983-c2c4-4028-9fde-12545a1841b3.png)
- In the file page, click Create

![image](https://user-images.githubusercontent.com/42840524/232911819-bc38b7f7-414c-4d42-9a56-fc8a732d12c8.png)
- Fill in the form

![image](https://user-images.githubusercontent.com/42840524/232911961-878d9f28-75b8-46ba-9539-aca465a793b8.png)

- In the home page, you should now see the new card

![image](https://user-images.githubusercontent.com/42840524/232912252-c401fe50-787a-4afc-8c4d-e180f9cc5c4f.png)

- Click on the card and start translation or export to xlsx

### Exporting the engine messages
To get the JSON for others languages, connect to a database where the latest english messages have been installed and run the following query

```sql
select 
   json_object(
      key 'lang' value :lang,
      key 'messages' value
   json_arrayagg(
      json_object(
         key 'text_key' value enm.fmsg_message_key,
         key 'source' value enm.fmsg_message_content,
         key 'target' value coalesce(ent.fmsg_message_content, enm.fmsg_message_content)
      pretty)
   returning clob pretty)
   returning clob pretty)
from flow_messages enm
left join flow_messages ent
  on ent.fmsg_message_key = enm.fmsg_message_key
  and ent.fmsg_lang = :lang
where enm.fmsg_lang = 'en';

```

### Update translatable and need_translation for new languages
```sql
-- Make not translatable based on fr language
update translation tr
   set tr.translatable = 0,
       tr.need_translation = 0
where tr.flow_version = :flow_version
and tr.translatable = 1
and tr.text_key in (
   select ref.text_key
   from translation ref
   where ref.lang = :base_lang
   and ref.flow_version = :flow_version
   and ref.translatable = 0
);

-- Make translatable based on fr language
update translation tr
  set tr.translatable = 1
where tr.flow_version = :flow_version
and tr.translatable = 0
and tr.text_key not in (
   select ref.text_key
   from translation ref
   where ref.lang = :base_lang
   and ref.flow_version = :flow_version
   and ref.translatable = 0
);
```

### Translation Style Guide

1. 'Flows for APEX' should not be translated.
2. 'APEX" should not be translated.
3.  ID, BPMN, JSON, XML should all be uppercase - not Id, Json, Html, Xml.
4.  JSONPath is correctly capitalised and spaced as JSONPath.
4.  For buttons, please translate both the title and he aria-label attributes (for screen readers). e,g., 
<button type="button" title="Ações" aria-label="Ações" 

