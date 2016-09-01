[Pivotal Tracker #120388273: As an NYU Patron, I want to discover issues of The Liberator in Bobcat, so that I can use these resources in my research.](https://www.pivotaltracker.com/n/projects/1025368/stories/120388273)


|Ichabod|Liberator|Multivalue|Notes|Example|
|-------|---------|----------|-----|-------|
|addinfolink|||||
|addinfotext|||||
|available|ss_handle|N||http://hdl.handle.net/2333.1/9s4mw87m|
|citation||Might need to be constructed using multiple fields.||
|contributor|||||
|creator|sm_author|Y||<ul><li>Eastman, Max, 1883-1969, ed.</li><li>Eastman, Crystal, 1881-1928, ed.</li><li>Watts, Theodore F., ctb.</li>|
|data_provider|sm_provider_code|Y|Two possibilities:<ul><li>Might want to have Ichabod translate the code into the label.  RStar and Viewer Drupal have list of all providers for Viewer.</li><li>This field should always have value "NYU", to meet DPLA's requirements downstream.  Should be populated on export, not on ingest into Ichabod.|<ul><li>tamwag</li><li>NYU</li></ul>|
|date|ss_publication_date_text|N|There is a multi-valued sm_publication_date_text field|January 1919|
|description|||Might need to hardcode this.||
|discoverable|||||
|edition|||||
|format|n/a|n/a|n/a|Use `type` field for format.|
|geometry|n/a|n/a|n/a|n/a|
|identifier|ss_handle|N||http://hdl.handle.net/2333.1/9s4mw87m|
|isbn|n/a|n/a|n/a|n/a|
|language|sm_language_code|Y||eng|
|location|||||
|publisher|sm_publisher|Y||Liberator Publishing Co.|
|relation|||||
|repo|||||
|resource_set|||||
|restrictions|||||
|rights|||||
|series|n/a|n/a|n/a|This is intended to be used for searching for all items in a collection.  Should not contain the volume number for a periodical.|
|subject|sm_subject_label|Y||<ul><li>Socialism -- Periodicals</li><li> Socialism -- United States -- Periodicals</li><li> Communism -- Periodicals</li>|
<str>Communism -- United States -- Periodicals</str>|
|subject_spatial|n/a|n/a|n/a|n/a|
|subject_temporal|n/a|n/a|n/a|n/a|
|title|ss_title|N||The Liberator, January 1919|
|type|"Journal"||||
|version|||||