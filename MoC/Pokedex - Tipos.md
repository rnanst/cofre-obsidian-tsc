---
tags: computação/progweb
criação: 2026-11-19
obsidianUIMode:
---
```ts
interface PokemonType {
	id: number;
	name: string;
}

interface PokemonSummary {
  id: number;
  name: string;
  type: string;
}

interface PokemonListResponse {
  page: number;
  totalPages: number;
  results: PokemonSummary[];
}

interface PokemonDetails {
	id: number;
	name: string;
	types: string[];
	stats: {
		height: number;
		weight: number;
		hp: number;
	   attack: number;
		defense: number;
		speed: number;
  };
  evolutionChain: number[];
}

interface Team {
	id: number;
	pokemons: number[];
	name: string;
	createdAt: string;
}
```

