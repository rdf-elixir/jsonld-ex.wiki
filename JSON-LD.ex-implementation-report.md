These are the results for the tests of the [JSON-LD test suite](http://json-ld.org/test-suite/)

A proper [JSON-LD EARL implementation report](http://json-ld.org/test-suite/reports/) will be produced as soon as the required infrastructure is available to produce it automatically.


### Compaction

All tests passing.


### Expansion

- [Issue #1](https://github.com/marcelotto/jsonld-ex/issues/1) causes the following tests to fail. Note that actually correct values are produced, but the ordering is different, which from a graph perspective is irrelevant.
  - _Test 0034 - Multiple properties expanding to the same IRI_
  - _Test 0035 - Language maps with @vocab, default language, and colliding property_
  - _Test 0038 - Expanding blank node labels_
- _Test 0062 - Various relative IRIs with with @base_: The incomplete Elixir implementation of the URI merge algorithm from RFC3986, section 5.2.2, causes one of the relative URIs of this test to be expanded to a wrong URI. [Pull request #6208 of Elixir](https://github.com/elixir-lang/elixir/pull/6208) should fix this and will probably be rolled out with Elixir 1.5.


### Flattening

- [Issue #1](https://github.com/marcelotto/jsonld-ex/issues/1) causes the following tests to fail. Note that actually correct values are produced, but the ordering is different, which from a graph perspective is irrelevant.
  - _Test 0034 - Multiple properties expanding to the same IRI_
  - _Test 0035 - Language maps with @vocab, default language, and colliding property_
  - _Test 0038 - Flattening blank node labels_


### Remote document

Not implemented yet.


### Error handling

All tests except the ones using remote documents (0002, 0003, 0004, 0005) are passing.


### Transform JSON-LD to RDF

- _Test 0118 - produce generalized RDF flag_: This is also caused by [Issue #1](https://github.com/marcelotto/jsonld-ex/issues/1). The different ordering during expansion causes the generation of different blank nodes, but the produced graph is isomorph to test graph.
- _Test 0102 - Various relative IRIs with with @base_: The incomplete Elixir implementation of the URI merge algorithm from RFC3986, section 5.2.2, causes one of the relative URIs of this test to be expanded to a wrong URI. [Pull request #6208 of Elixir](https://github.com/elixir-lang/elixir/pull/6208) should fix this and will probably be rolled out with Elixir 1.5.


### Transform RDF to JSON-LD

- _Test 0020_ and _Test 0021_ fail due to a [bug in the spec](https://github.com/json-ld/json-ld.org/issues/357) itself. Hopefully this gets fixed in JSON-LD 1.1.
- Another, more fundamental ordering problem causes the following tests to fail:
  - _Test 0001 - Object Lists_
  - _Test 0002 - Native Types_
  - _Test 0017 - Remove duplicate triples_
  - _Test 0018 - use native types flag set to true_
  - _Test 0019 - use rdf:type flag set to false_

The later failing tests result from a missing property of Elixir's maps, used for the input data: Elixir's maps have no order, esp. the order is independent of the additions, i.e. 

```elixir
%{} |> Map.put(true, 1)  |> Map.put(false, 1)
%{} |> Map.put(false, 1) |> Map.put(true, 1)
```

both result in Maps with the same ordering of the values. So, fixing that would require a different representation of graphs in RDF.ex in general.

Note that actually correct values are produced, only the ordering is different, which from a graph perspective is irrelevant.

