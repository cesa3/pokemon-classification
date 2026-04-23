## Pokémon **(group)**

### Abilities **(endpoint)**

Abilities provide passive effects for Pokémon in battle or in the overworld. Pokémon have multiple possible abilities but can have only one ability at a time. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Ability) for greater detail.

**GET** https://pokeapi.co/api/v2/ability/{id or name}/

* * id:1
  * name:"stench"
  * is_main_series:true
  * * name:"generation-iii"
    * url:"https://pokeapi.co/api/v2/generation/3/"
  * * * name:"Stench"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
  * * * effect:"This Pokémon's damaging moves have a 10% chance to make the target [flinch]{mechanic:flinch} with each hit if they do not already cause flinching as a secondary effect. This ability does not stack with a held item. Overworld: The wild encounter rate is halved while this Pokémon is first in the party."
      * short_effect:"Has a 10% chance of making target Pokémon [flinch]{mechanic:flinch} with each hit."
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
  * * * * name:"black-white"
        * url:"https://pokeapi.co/api/v2/version-group/11/"
  * * * flavor_text:"è‡­ãã¦ã€€ç›¸æ‰‹ãŒ ã²ã‚‹ã‚€ã€€ã“ã¨ãŒã‚ã‚‹ã€‚"
      * * name:"ja-kanji"
        * url:"https://pokeapi.co/api/v2/language/11/"
      * * name:"x-y"
        * url:"https://pokeapi.co/api/v2/version-group/15/"
  * * * is_hidden:true
      * slot:3
      * * name:"gloom"
        * url:"https://pokeapi.co/api/v2/pokemon/44/"

[X] View raw JSON (1.896 kB, 68 lines)

#### Ability **(type)**

| Name                | Description                                                                   | Type                                                                                                                      |
| ------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| id                  | The identifier for this resource.                                             | *integer*                                                                                                               |
| name                | The name for this resource.                                                   | *string*                                                                                                                |
| is_main_series      | Whether or not this ability originated in the main series of the video games. | *boolean*                                                                                                               |
| generation          | The generation this ability originated in.                                    | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Generation](https://pokeapi.co/docs/v2#generation)* ) |
| names               | The name of this resource listed in different languages.                      | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                              |
| effect_entries      | The effect of this ability listed in different languages.                     | list*[VerboseEffect](https://pokeapi.co/docs/v2#verboseeffect)*                                                            |
| effect_changes      | The list of previous effects this ability has had across version groups.      | list*[AbilityEffectChange](https://pokeapi.co/docs/v2#abilityeffectchange)*                                                |
| flavor_text_entries | The flavor text of this ability listed in different languages.                | list*[AbilityFlavorText](https://pokeapi.co/docs/v2#abilityflavortext)*                                                    |
| pokemon             | A list of Pokémon that could potentially have this ability.                  | list*[AbilityPokemon](https://pokeapi.co/docs/v2#abilitypokemon)*                                                          |

#### AbilityEffectChange **(type)**

| Name           | Description                                                                | Type                                                                                                                          |
| -------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| effect_entries | The previous effect of this ability listed in different languages.         | list*[Effect](https://pokeapi.co/docs/v2#effect)*                                                                              |
| version_group  | The version group in which the previous effect of this ability originated. | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[VersionGroup](https://pokeapi.co/docs/v2#versiongroup)* ) |

#### AbilityFlavorText **(type)**

| Name          | Description                                                    | Type                                                                                                                          |
| ------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| flavor_text   | The localized name for an API resource in a specific language. | *string*                                                                                                                    |
| language      | The language this text resource is in.                         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Language](https://pokeapi.co/docs/v2#language)* )         |
| version_group | The version group that uses this flavor text.                  | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[VersionGroup](https://pokeapi.co/docs/v2#versiongroup)* ) |

#### AbilityPokemon **(type)**

| Name      | Description                                                                                                                                               | Type                                                                                                                |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| is_hidden | Whether or not this a hidden ability for the referenced Pokémon.                                                                                         | *boolean*                                                                                                         |
| slot      | Pokémon have 3 ability 'slots' which hold references to possible abilities they could have. This is the slot of this ability for the referenced pokemon. | *integer*                                                                                                         |
| pokemon   | The Pokémon this ability could belong to.                                                                                                                | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Pokemon](https://pokeapi.co/docs/v2#pokemon)* ) |

### Characteristics **(endpoint)**

Characteristics indicate which stat contains a Pokémon's highest IV. A Pokémon's Characteristic is determined by the remainder of its highest IV divided by 5 (gene_modulo). Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Characteristic) for greater detail.

**GET** https://pokeapi.co/api/v2/characteristic/{id}/

* * id:1
  * gene_modulo:0
  * * name:"hp"
    * url:"https://pokeapi.co/api/v2/stat/1/"
  * * * description:"Loves to eat"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"

[X] View raw JSON (0.383 kB, 26 lines)

#### Characteristic **(type)**

| Name            | Description                                                                                                              | Type                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| id              | The identifier for this resource.                                                                                        | *integer*                                                                                                   |
| gene_modulo     | The remainder of the highest stat/IV divided by 5.                                                                       | *integer*                                                                                                   |
| possible_values | The possible values of the highest stat that would result in a Pokémon recieving this characteristic when divided by 5. | list**integer**                                                                                         |
| highest_stat    | The stat which results in this characteristic.                                                                           | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Stat](https://pokeapi.co/docs/v2#stat)* ) |
| descriptions    | The descriptions of this characteristic listed in different languages.                                                   | list*[Description](https://pokeapi.co/docs/v2#description)*                                                    |

### Egg Groups **(endpoint)**

Egg Groups are categories which determine which Pokémon are able to interbreed. Pokémon may belong to either one or two Egg Groups. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Egg_Group) for greater detail.

**GET** https://pokeapi.co/api/v2/egg-group/{id or name}/

* * id:1
  * name:"monster"
  * * * name:"かいじゅう"
      * * name:"ja"
        * url:"https://pokeapi.co/api/v2/language/1/"
  * * * name:"bulbasaur"
      * url:"https://pokeapi.co/api/v2/pokemon-species/1/"

[X] View raw JSON (0.329 kB, 19 lines)

#### EggGroup **(type)**

| Name            | Description                                                        | Type                                                                                                                                      |
| --------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| id              | The identifier for this resource.                                  | *integer*                                                                                                                               |
| name            | The name for this resource.                                        | *string*                                                                                                                                |
| names           | The name of this resource listed in different languages.           | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                              |
| pokemon_species | A list of all Pokémon species that are members of this egg group. | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* )* |

### Genders **(endpoint)**

Genders were introduced in Generation II for the purposes of breeding Pokémon but can also result in visual differences or even different evolutionary lines. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Gender) for greater detail.

**GET** https://pokeapi.co/api/v2/gender/{id or name}/

* * id:1
  * name:"female"
  * * * rate:1
      * * name:"bulbasaur"
        * url:"https://pokeapi.co/api/v2/pokemon-species/1/"
  * * * name:"wormadam"
      * url:"https://pokeapi.co/api/v2/pokemon-species/413/"

[X] View raw JSON (0.359 kB, 19 lines)

#### Gender **(type)**

| Name                    | Description                                                                                       | Type                                                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| id                      | The identifier for this resource.                                                                 | *integer*                                                                                                                               |
| name                    | The name for this resource.                                                                       | *string*                                                                                                                                |
| pokemon_species_details | A list of Pokémon species that can be this gender and how likely it is that they will be.        | list*[PokemonSpeciesGender](https://pokeapi.co/docs/v2#pokemonspeciesgender)*                                                              |
| required_for_evolution  | A list of Pokémon species that required this gender in order for a Pokémon to evolve into them. | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* )* |

#### PokemonSpeciesGender **(type)**

| Name            | Description                                                                 | Type                                                                                                                              |
| --------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| rate            | The chance of this Pokémon being female, in eighths; or -1 for genderless. | *integer*                                                                                                                       |
| pokemon_species | A Pokémon species that can be the referenced gender.                       | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* ) |

### Growth Rates **(endpoint)**

Growth rates are the speed with which Pokémon gain levels through experience. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Experience) for greater detail.

**GET** https://pokeapi.co/api/v2/growth-rate/{id or name}/

* * id:1
  * name:"slow"
  * formula:"\frac{5x^3}{4}"
  * * * description:"langsam"
      * * name:"de"
        * url:"https://pokeapi.co/api/v2/language/6/"
  * * * level:100
      * experience:1250000
  * * * name:"growlithe"
      * url:"https://pokeapi.co/api/v2/pokemon-species/58/"

[X] View raw JSON (0.444 kB, 26 lines)

#### GrowthRate **(type)**

| Name            | Description                                                                                    | Type                                                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| id              | The identifier for this resource.                                                              | *integer*                                                                                                                               |
| name            | The name for this resource.                                                                    | *string*                                                                                                                                |
| formula         | The formula used to calculate the rate at which the Pokémon species gains level.              | *string*                                                                                                                                |
| descriptions    | The descriptions of this characteristic listed in different languages.                         | list*[Description](https://pokeapi.co/docs/v2#description)*                                                                                |
| levels          | A list of levels and the amount of experienced needed to atain them based on this growth rate. | list*[GrowthRateExperienceLevel](https://pokeapi.co/docs/v2#growthrateexperiencelevel)*                                                    |
| pokemon_species | A list of Pokémon species that gain levels at this growth rate.                               | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* )* |

#### GrowthRateExperienceLevel **(type)**

| Name       | Description                                                      | Type        |
| ---------- | ---------------------------------------------------------------- | ----------- |
| level      | The level gained.                                                | *integer* |
| experience | The amount of experience required to reach the referenced level. | *integer* |

### Natures **(endpoint)**

Natures influence how a Pokémon's stats grow. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Nature) for greater detail.

**GET** https://pokeapi.co/api/v2/nature/{id or name}/

* * id:2
  * name:"bold"
  * * name:"attack"
    * url:"https://pokeapi.co/api/v2/stat/2/"
  * * name:"defense"
    * url:"https://pokeapi.co/api/v2/stat/3/"
  * * name:"sour"
    * url:"https://pokeapi.co/api/v2/berry-flavor/5/"
  * * name:"spicy"
    * url:"https://pokeapi.co/api/v2/berry-flavor/1/"
  * * * max_change:-2
      * * name:"speed"
        * url:"https://pokeapi.co/api/v2/pokeathlon-stat/1/"
  * * * low_hp_preference:32
      * high_hp_preference:30
      * * name:"attack"
        * url:"https://pokeapi.co/api/v2/move-battle-style/1/"
  * * * name:"がんばりや"
      * * name:"ja"
        * url:"https://pokeapi.co/api/v2/language/1/"

[X] View raw JSON (1.031 kB, 48 lines)

#### Nature **(type)**

| Name                          | Description                                                                                                            | Type                                                                                                                        |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| id                            | The identifier for this resource.                                                                                      | *integer*                                                                                                                 |
| name                          | The name for this resource.                                                                                            | *string*                                                                                                                  |
| decreased_stat                | The stat decreased by 10% in Pokémon with this nature.                                                                | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Stat](https://pokeapi.co/docs/v2#stat)* )               |
| increased_stat                | The stat increased by 10% in Pokémon with this nature.                                                                | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Stat](https://pokeapi.co/docs/v2#stat)* )               |
| hates_flavor                  | The flavor hated by Pokémon with this nature.                                                                         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[BerryFlavor](https://pokeapi.co/docs/v2#berryflavor)* ) |
| likes_flavor                  | The flavor liked by Pokémon with this nature.                                                                         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[BerryFlavor](https://pokeapi.co/docs/v2#berryflavor)* ) |
| pokeathlon_stat_changes       | A list of Pokéathlon stats this nature effects and how much it effects them.                                          | list*[NatureStatChange](https://pokeapi.co/docs/v2#naturestatchange)*                                                        |
| move_battle_style_preferences | A list of battle styles and how likely a Pokémon with this nature is to use them in the Battle Palace or Battle Tent. | list*[MoveBattleStylePreference](https://pokeapi.co/docs/v2#movebattlestylepreference)*                                      |
| names                         | The name of this resource listed in different languages.                                                               | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                |

#### NatureStatChange **(type)**

| Name            | Description              | Type                                                                                                                              |
| --------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| max_change      | The amount of change.    | *integer*                                                                                                                       |
| pokeathlon_stat | The stat being affected. | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokeathlonStat](https://pokeapi.co/docs/v2#pokeathlonstat)* ) |

#### MoveBattleStylePreference **(type)**

| Name               | Description                                                    | Type                                                                                                                                |
| ------------------ | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| low_hp_preference  | Chance of using the move, in percent, if HP is under one half. | *integer*                                                                                                                         |
| high_hp_preference | Chance of using the move, in percent, if HP is over one half.  | *integer*                                                                                                                         |
| move_battle_style  | The move battle style.                                         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[MoveBattleStyle](https://pokeapi.co/docs/v2#movebattlestyle)* ) |

### Pokeathlon Stats **(endpoint)**

Pokeathlon Stats are different attributes of a Pokémon's performance in Pokéathlons. In Pokéathlons, competitions happen on different courses; one for each of the different Pokéathlon stats. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9athlon) for greater detail.

**GET** https://pokeapi.co/api/v2/pokeathlon-stat/{id or name}/

* * id:1
  * name:"speed"
  * * * * max_change:2
        * * name:"timid"
          * url:"https://pokeapi.co/api/v2/nature/5/"
    * * * max_change:-1
        * * name:"hardy"
          * url:"https://pokeapi.co/api/v2/nature/1/"
  * * * name:"Speed"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"

[X] View raw JSON (0.576 kB, 33 lines)

#### PokeathlonStat **(type)**

| Name              | Description                                                                      | Type                                                                                     |
| ----------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| id                | The identifier for this resource.                                                | *integer*                                                                              |
| name              | The name for this resource.                                                      | *string*                                                                               |
| names             | The name of this resource listed in different languages.                         | list*[Name](https://pokeapi.co/docs/v2#name)*                                             |
| affecting_natures | A detail of natures which affect this Pokéathlon stat positively or negatively. | [NaturePokeathlonStatAffectSets](https://pokeapi.co/docs/v2#naturepokeathlonstataffectsets) |

#### NaturePokeathlonStatAffectSets **(type)**

| Name     | Description                                                            | Type                                                                                     |
| -------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| increase | A list of natures and how they change the referenced Pokéathlon stat. | list*[NaturePokeathlonStatAffect](https://pokeapi.co/docs/v2#naturepokeathlonstataffect)* |
| decrease | A list of natures and how they change the referenced Pokéathlon stat. | list*[NaturePokeathlonStatAffect](https://pokeapi.co/docs/v2#naturepokeathlonstataffect)* |

#### NaturePokeathlonStatAffect **(type)**

| Name       | Description                                                      | Type                                                                                                              |
| ---------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| max_change | The maximum amount of change to the referenced Pokéathlon stat. | *integer*                                                                                                       |
| nature     | The nature causing the change.                                   | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Nature](https://pokeapi.co/docs/v2#nature)* ) |

### Pokemon **(endpoint)**

Pokémon are the creatures that inhabit the world of the Pokémon games. They can be caught using Pokéballs and trained by battling with other Pokémon. Each Pokémon belongs to a specific species but may take on a variant which makes it differ from other Pokémon of the same species, such as base stats, available abilities and typings. See [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9mon_(species)) for greater detail.

**GET** https://pokeapi.co/api/v2/pokemon/{id or name}/

* * id:35
  * name:"clefairy"
  * base_experience:113
  * height:6
  * is_default:true
  * order:56
  * weight:75
  * * * is_hidden:true
      * slot:3
      * * name:"friend-guard"
        * url:"https://pokeapi.co/api/v2/ability/132/"
  * * * name:"clefairy"
      * url:"https://pokeapi.co/api/v2/pokemon-form/35/"
  * * * game_index:35
      * * name:"white-2"
        * url:"https://pokeapi.co/api/v2/version/22/"
  * * * * name:"moon-stone"
        * url:"https://pokeapi.co/api/v2/item/81/"
  * location_area_encounters:"/api/v2/pokemon/35/encounters"
  * * * * name:"pound"
        * url:"https://pokeapi.co/api/v2/move/1/"
  * * name:"clefairy"
    * url:"https://pokeapi.co/api/v2/pokemon-species/35/"
  * * latest:"https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/latest/35.ogg"
    * legacy:"https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/legacy/35.ogg"
  * * * base_stat:35
      * effort:0
      * * name:"speed"
        * url:"https://pokeapi.co/api/v2/stat/6/"
  * * * slot:1
      * * name:"fairy"
        * url:"https://pokeapi.co/api/v2/type/18/"
  * * * * name:"generation-v"
        * url:"https://pokeapi.co/api/v2/generation/5/"
  * * * * name:"generation-iv"
        * url:"https://pokeapi.co/api/v2/generation/4/"

[X] View raw JSON (15.38 kB, 309 lines)

#### Pokemon **(type)**

| Name                     | Description                                                                                                                                                                         | Type                                                                                                                                |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| id                       | The identifier for this resource.                                                                                                                                                   | *integer*                                                                                                                         |
| name                     | The name for this resource.                                                                                                                                                         | *string*                                                                                                                          |
| base_experience          | The base experience gained for defeating this Pokémon.                                                                                                                             | *integer*                                                                                                                         |
| height                   | The height of this Pokémon in decimetres.                                                                                                                                          | *integer*                                                                                                                         |
| is_default               | Set for exactly one Pokémon used as the default for each species.                                                                                                                  | *boolean*                                                                                                                         |
| order                    | Order for sorting. Almost national order, except families are grouped together.                                                                                                     | *integer*                                                                                                                         |
| weight                   | The weight of this Pokémon in hectograms.                                                                                                                                          | *integer*                                                                                                                         |
| abilities                | A list of abilities this Pokémon could potentially have.                                                                                                                           | list*[PokemonAbility](https://pokeapi.co/docs/v2#pokemonability)*                                                                    |
| forms                    | A list of forms this Pokémon can take on.                                                                                                                                          | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonForm](https://pokeapi.co/docs/v2#pokemonform)* )* |
| game_indices             | A list of game indices relevent to Pokémon item by generation.                                                                                                                     | list*[VersionGameIndex](https://pokeapi.co/docs/v2#versiongameindex)*                                                                |
| held_items               | A list of items this Pokémon may be holding when encountered.                                                                                                                      | list*[PokemonHeldItem](https://pokeapi.co/docs/v2#pokemonhelditem)*                                                                  |
| location_area_encounters | A link to a list of location areas, as well as encounter details pertaining to specific versions.                                                                                   | *string*                                                                                                                          |
| moves                    | A list of moves along with learn methods and level details pertaining to specific version groups.                                                                                   | list*[PokemonMove](https://pokeapi.co/docs/v2#pokemonmove)*                                                                          |
| past_types               | A list of details showing types this pokémon had in previous generations                                                                                                           | list*[PokemonTypePast](https://pokeapi.co/docs/v2#pokemontypepast)*                                                                  |
| past_abilities           | A list of details showing abilities this pokémon had in previous generations                                                                                                       | list*[PokemonAbilityPast](https://pokeapi.co/docs/v2#pokemonabilitypast)*                                                            |
| past_stats               | A list of details showing stats this pokémon had in previous generations                                                                                                           | list*[PokemonStatPast](https://pokeapi.co/docs/v2#pokemonstatpast)*                                                                  |
| sprites                  | A set of sprites used to depict this Pokémon in the game. A visual representation of the various sprites can be found at[PokeAPI/sprites](https://github.com/PokeAPI/sprites#sprites) | [PokemonSprites](https://pokeapi.co/docs/v2#pokemonsprites)                                                                            |
| cries                    | A set of cries used to depict this Pokémon in the game. A visual representation of the various cries can be found at[PokeAPI/cries](https://github.com/PokeAPI/cries#cries)           | [PokemonCries](https://pokeapi.co/docs/v2#pokemoncries)                                                                                |
| species                  | The species this Pokémon belongs to.                                                                                                                                               | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* )   |
| stats                    | A list of base stat values for this Pokémon.                                                                                                                                       | list*[PokemonStat](https://pokeapi.co/docs/v2#pokemonstat)*                                                                          |
| types                    | A list of details showing types this Pokémon has.                                                                                                                                  | list*[PokemonType](https://pokeapi.co/docs/v2#pokemontype)*                                                                          |

#### PokemonAbility **(type)**

| Name      | Description                                              | Type                                                                                                                |
| --------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| is_hidden | Whether or not this is a hidden ability.                 | *boolean*                                                                                                         |
| slot      | The slot this ability occupies in this Pokémon species. | *integer*                                                                                                         |
| ability   | The ability the Pokémon may have.                       | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Ability](https://pokeapi.co/docs/v2#ability)* ) |

#### PokemonType **(type)**

| Name | Description                                   | Type                                                                                                          |
| ---- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| slot | The order the Pokémon's types are listed in. | *integer*                                                                                                   |
| type | The type the referenced Pokémon has.         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* ) |

#### PokemonFormType **(type)**

| Name | Description                                   | Type                                                                                                          |
| ---- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| slot | The order the Pokémon's types are listed in. | *integer*                                                                                                   |
| type | The type the referenced Form has.             | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* ) |

#### PokemonTypePast **(type)**

| Name       | Description                                                                      | Type                                                                                                                      |
| ---------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| generation | The last generation in which the referenced pokémon had the listed types.       | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Generation](https://pokeapi.co/docs/v2#generation)* ) |
| types      | The types the referenced pokémon had up to and including the listed generation. | list*[PokemonType](https://pokeapi.co/docs/v2#pokemontype)*                                                                |

#### PokemonAbilityPast **(type)**

| Name       | Description                                                                                                                  | Type                                                                                                                      |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| generation | The last generation in which the referenced pokémon had the listed abilities.                                               | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Generation](https://pokeapi.co/docs/v2#generation)* ) |
| abilities  | The abilities the referenced pokémon had up to and including the listed generation. If null, the slot was previously empty. | list*[PokemonAbility](https://pokeapi.co/docs/v2#pokemonability)*                                                          |

#### PokemonStatPast **(type)**

| Name       | Description                                                                | Type                                                                                                                      |
| ---------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| generation | The last generation in which the referenced pokémon had the listed stats. | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Generation](https://pokeapi.co/docs/v2#generation)* ) |
| stats      | The stat the Pokémon had up to and including the listed generation.       | list*[PokemonStat](https://pokeapi.co/docs/v2#pokemonstat)*                                                                |

#### PokemonHeldItem **(type)**

| Name            | Description                                                      | Type                                                                                                          |
| --------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| item            | The item the referenced Pokémon holds.                          | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Item](https://pokeapi.co/docs/v2#item)* ) |
| version_details | The details of the different versions in which the item is held. | list*[PokemonHeldItemVersion](https://pokeapi.co/docs/v2#pokemonhelditemversion)*                              |

#### PokemonHeldItemVersion **(type)**

| Name    | Description                            | Type                                                                                                                |
| ------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| version | The version in which the item is held. | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Version](https://pokeapi.co/docs/v2#version)* ) |
| rarity  | How often the item is held.            | *integer*                                                                                                         |

#### PokemonMove **(type)**

| Name                  | Description                                                          | Type                                                                                                          |
| --------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| move                  | The move the Pokémon can learn.                                     | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Move](https://pokeapi.co/docs/v2#move)* ) |
| version_group_details | The details of the version in which the Pokémon can learn the move. | list*[PokemonMoveVersion](https://pokeapi.co/docs/v2#pokemonmoveversion)*                                      |

#### PokemonMoveVersion **(type)**

| Name              | Description                                                                                                  | Type                                                                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| move_learn_method | The method by which the move is learned.                                                                     | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[MoveLearnMethod](https://pokeapi.co/docs/v2#movelearnmethod)* ) |
| version_group     | The version group in which the move is learned.                                                              | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[VersionGroup](https://pokeapi.co/docs/v2#versiongroup)* )       |
| level_learned_at  | The minimum level to learn the move.                                                                         | *integer*                                                                                                                         |
| order             | Order by which the pokemon will learn the move. A newly learnt move will replace the move with lowest order. | *integer*                                                                                                                         |

#### PokemonStat **(type)**

| Name      | Description                                          | Type                                                                                                          |
| --------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| stat      | The stat the Pokémon has.                           | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Stat](https://pokeapi.co/docs/v2#stat)* ) |
| effort    | The effort points (EV) the Pokémon has in the stat. | *integer*                                                                                                   |
| base_stat | The base value of the stat.                          | *integer*                                                                                                   |

#### PokemonSprites **(type)**

| Name               | Description                                                           | Type       |
| ------------------ | --------------------------------------------------------------------- | ---------- |
| front_default      | The default depiction of this Pokémon from the front in battle.      | *string* |
| front_shiny        | The shiny depiction of this Pokémon from the front in battle.        | *string* |
| front_female       | The female depiction of this Pokémon from the front in battle.       | *string* |
| front_shiny_female | The shiny female depiction of this Pokémon from the front in battle. | *string* |
| back_default       | The default depiction of this Pokémon from the back in battle.       | *string* |
| back_shiny         | The shiny depiction of this Pokémon from the back in battle.         | *string* |
| back_female        | The female depiction of this Pokémon from the back in battle.        | *string* |
| back_shiny_female  | The shiny female depiction of this Pokémon from the back in battle.  | *string* |

#### PokemonCries **(type)**

| Name   | Description                                  | Type       |
| ------ | -------------------------------------------- | ---------- |
| latest | The latest depiction of this Pokémon's cry. | *string* |
| legacy | The legacy depiction of this Pokémon's cry. | *string* |

### Pokemon Location Areas **(endpoint)**

Pokémon Location Areas are ares where Pokémon can be found.

**GET** https://pokeapi.co/api/v2/pokemon/{id or name}/encounters

* * * * name:"kanto-route-2-south-towards-viridian-city"
      * url:"https://pokeapi.co/api/v2/location-area/296/"

[X] View raw JSON (0.837 kB, 34 lines)

#### LocationAreaEncounter **(type)**

| Name            | Description                                                                       | Type                                                                                                                          |
| --------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| location_area   | The location area the referenced Pokémon can be encountered in.                  | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[LocationArea](https://pokeapi.co/docs/v2#locationarea)* ) |
| version_details | A list of versions and encounters with the referenced Pokémon that might happen. | list*[VersionEncounterDetail](https://pokeapi.co/docs/v2#versionencounterdetail)*                                              |

### Pokemon Colors **(endpoint)**

Colors used for sorting Pokémon in a Pokédex. The color listed in the Pokédex is usually the color most apparent or covering each Pokémon's body. No orange category exists; Pokémon that are primarily orange are listed as red or brown.

**GET** https://pokeapi.co/api/v2/pokemon-color/{id or name}/

* * id:1
  * name:"black"
  * * * name:"é»’ã„"
      * * name:"ja"
        * url:"https://pokeapi.co/api/v2/language/1/"
  * * * name:"snorlax"
      * url:"https://pokeapi.co/api/v2/pokemon-species/143/"

[X] View raw JSON (0.326 kB, 19 lines)

#### PokemonColor **(type)**

| Name            | Description                                              | Type                                                                                                                                      |
| --------------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| id              | The identifier for this resource.                        | *integer*                                                                                                                               |
| name            | The name for this resource.                              | *string*                                                                                                                                |
| names           | The name of this resource listed in different languages. | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                              |
| pokemon_species | A list of the Pokémon species that have this color.     | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* )* |

### Pokemon Forms **(endpoint)**

Some Pokémon may appear in one of multiple, visually different forms. These differences are purely cosmetic. For variations within a Pokémon species, which do differ in more than just visuals, the 'Pokémon' entity is used to represent such a variety.

**GET** https://pokeapi.co/api/v2/pokemon-form/{id or name}/

* * id:10041
  * name:"arceus-bug"
  * order:631
  * form_order:7
  * is_default:false
  * is_battle_only:false
  * is_mega:false
  * form_name:"bug"
  * * name:"arceus"
    * url:"https://pokeapi.co/api/v2/pokemon/493/"
  * * * slot:1
      * * name:"bug"
        * url:"https://pokeapi.co/api/v2/type/7/"
  * * name:"diamond-pearl"
    * url:"https://pokeapi.co/api/v2/version-group/8/"

[X] View raw JSON (1.103 kB, 37 lines)

#### PokemonForm **(type)**

| Name           | Description                                                                                                                                              | Type                                                                                                                          |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| id             | The identifier for this resource.                                                                                                                        | *integer*                                                                                                                   |
| name           | The name for this resource.                                                                                                                              | *string*                                                                                                                    |
| order          | The order in which forms should be sorted within all forms. Multiple forms may have equal order, in which case they should fall back on sorting by name. | *integer*                                                                                                                   |
| form_order     | The order in which forms should be sorted within a species' forms.                                                                                       | *integer*                                                                                                                   |
| is_default     | True for exactly one form used as the default for each Pokémon.                                                                                         | *boolean*                                                                                                                   |
| is_battle_only | Whether or not this form can only happen during battle.                                                                                                  | *boolean*                                                                                                                   |
| is_mega        | Whether or not this form requires mega evolution.                                                                                                        | *boolean*                                                                                                                   |
| form_name      | The name of this form.                                                                                                                                   | *string*                                                                                                                    |
| pokemon        | The Pokémon that can take on this form.                                                                                                                 | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Pokemon](https://pokeapi.co/docs/v2#pokemon)* )           |
| types          | A list of details showing types this Pokémon form has.                                                                                                  | list*[PokemonFormType](https://pokeapi.co/docs/v2#pokemonformtype)*                                                            |
| sprites        | A set of sprites used to depict this Pokémon form in the game.                                                                                          | [PokemonFormSprites](https://pokeapi.co/docs/v2#pokemonformsprites)                                                              |
| version_group  | The version group this Pokémon form was introduced in.                                                                                                  | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[VersionGroup](https://pokeapi.co/docs/v2#versiongroup)* ) |
| names          | The form specific full name of this Pokémon form, or empty if the form does not have a specific name.                                                   | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                  |
| form_names     | The form specific form name of this Pokémon form, or empty if the form does not have a specific name.                                                   | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                  |

#### PokemonFormSprites **(type)**

| Name          | Description                                                           | Type       |
| ------------- | --------------------------------------------------------------------- | ---------- |
| front_default | The default depiction of this Pokémon form from the front in battle. | *string* |
| front_shiny   | The shiny depiction of this Pokémon form from the front in battle.   | *string* |
| back_default  | The default depiction of this Pokémon form from the back in battle.  | *string* |
| back_shiny    | The shiny depiction of this Pokémon form from the back in battle.    | *string* |

### Pokemon Habitats **(endpoint)**

Habitats are generally different terrain Pokémon can be found in but can also be areas designated for rare or legendary Pokémon.

**GET** https://pokeapi.co/api/v2/pokemon-habitat/{id or name}/

* * id:1
  * name:"cave"
  * * * name:"grottes"
      * * name:"fr"
        * url:"https://pokeapi.co/api/v2/language/5/"
  * * * name:"zubat"
      * url:"https://pokeapi.co/api/v2/pokemon-species/41/"

[X] View raw JSON (0.315 kB, 19 lines)

#### PokemonHabitat **(type)**

| Name            | Description                                                       | Type                                                                                                                                      |
| --------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| id              | The identifier for this resource.                                 | *integer*                                                                                                                               |
| name            | The name for this resource.                                       | *string*                                                                                                                                |
| names           | The name of this resource listed in different languages.          | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                              |
| pokemon_species | A list of the Pokémon species that can be found in this habitat. | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* )* |

### Pokemon Shapes **(endpoint)**

Shapes used for sorting Pokémon in a Pokédex.

**GET** https://pokeapi.co/api/v2/pokemon-shape/{id or name}/

* * id:1
  * name:"ball"
  * * * awesome_name:"Pomaceous"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
  * * * name:"Ball"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
  * * * name:"shellder"
      * url:"https://pokeapi.co/api/v2/pokemon-species/90/"

[X] View raw JSON (0.493 kB, 28 lines)

#### PokemonShape **(type)**

| Name            | Description                                                                 | Type                                                                                                                                      |
| --------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| id              | The identifier for this resource.                                           | *integer*                                                                                                                               |
| name            | The name for this resource.                                                 | *string*                                                                                                                                |
| awesome_names   | The "scientific" name of this Pokémon shape listed in different languages. | list*[AwesomeName](https://pokeapi.co/docs/v2#awesomename)*                                                                                |
| names           | The name of this resource listed in different languages.                    | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                              |
| pokemon_species | A list of the Pokémon species that have this shape.                        | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* )* |

#### AwesomeName **(type)**

| Name         | Description                                                                 | Type                                                                                                                  |
| ------------ | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| awesome_name | The localized "scientific" name for an API resource in a specific language. | *string*                                                                                                            |
| language     | The language this "scientific" name is in.                                  | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Language](https://pokeapi.co/docs/v2#language)* ) |

### Pokemon Species **(endpoint)**

A Pokémon Species forms the basis for at least one Pokémon. Attributes of a Pokémon species are shared across all varieties of Pokémon within the species. A good example is Wormadam; Wormadam is the species which can be found in three different varieties, Wormadam-Trash, Wormadam-Sandy and Wormadam-Plant.

**GET** https://pokeapi.co/api/v2/pokemon-species/{id or name}/

* * id:413
  * name:"wormadam"
  * order:441
  * gender_rate:8
  * capture_rate:45
  * base_happiness:70
  * is_baby:false
  * is_legendary:false
  * is_mythical:false
  * hatch_counter:15
  * has_gender_differences:false
  * forms_switchable:false
  * * name:"medium"
    * url:"https://pokeapi.co/api/v2/growth-rate/2/"
  * * * entry_number:45
      * * name:"kalos-central"
        * url:"https://pokeapi.co/api/v2/pokedex/12/"
  * * * name:"bug"
      * url:"https://pokeapi.co/api/v2/egg-group/3/"
  * * name:"gray"
    * url:"https://pokeapi.co/api/v2/pokemon-color/4/"
  * * name:"squiggle"
    * url:"https://pokeapi.co/api/v2/pokemon-shape/2/"
  * * name:"burmy"
    * url:"https://pokeapi.co/api/v2/pokemon-species/412/"
  * * url:"https://pokeapi.co/api/v2/evolution-chain/213/"
  * habitat:null
  * * name:"generation-iv"
    * url:"https://pokeapi.co/api/v2/generation/4/"
  * * * name:"Wormadam"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
  * * * flavor_text:"When the bulb on its back grows large, it appearsto lose the ability to stand on its hind legs."
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
      * * name:"red"
        * url:"https://pokeapi.co/api/v2/version/1/"
  * * * description:"Forms have different stats and movepools. During evolution, Burmy's current cloak becomes Wormadam's form, and can no longer be changed."
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
  * * * genus:"Bagworm"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"
  * * * is_default:true
      * * name:"wormadam-plant"
        * url:"https://pokeapi.co/api/v2/pokemon/413/"

[X] View raw JSON (2.373 kB, 102 lines)

#### PokemonSpecies **(type)**

| Name                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Type                                                                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| id                     | The identifier for this resource.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | *integer*                                                                                                                       |
| name                   | The name for this resource.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | *string*                                                                                                                        |
| order                  | The order in which species should be sorted. Based on National Dex order, except families are grouped together and sorted by stage.                                                                                                                                                                                                                                                                                                                                                                                                                                           | *integer*                                                                                                                       |
| gender_rate            | The chance of this Pokémon being female, in eighths; or -1 for genderless.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | *integer*                                                                                                                       |
| capture_rate           | The base capture rate; up to 255. The higher the number, the easier the catch.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | *integer*                                                                                                                       |
| base_happiness         | The happiness when caught by a normal Pokéball; up to 255. The higher the number, the happier the Pokémon.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | *integer*                                                                                                                       |
| is_baby                | Whether or not this is a baby Pokémon.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | *boolean*                                                                                                                       |
| is_legendary           | Whether or not this is a legendary Pokémon.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | *boolean*                                                                                                                       |
| is_mythical            | Whether or not this is a mythical Pokémon.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | *boolean*                                                                                                                       |
| hatch_counter          | Initial hatch counter: one must walk Y × (hatch_counter + 1) steps before this Pokémon's egg hatches, unless utilizing bonuses like Flame Body's. Y varies per generation. In Generations II, III, and VII, Egg cycles are 256 steps long. In Generation IV, Egg cycles are 255 steps long. In Pokémon Brilliant Diamond and Shining Pearl, Egg cycles are also 255 steps long, but are shorter on special dates. In Generations V and VI, Egg cycles are 257 steps long. In Pokémon Sword and Shield, and in Pokémon Scarlet and Violet, Egg cycles are 128 steps long. | *integer*                                                                                                                       |
| has_gender_differences | Whether or not this Pokémon has visual gender differences.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | *boolean*                                                                                                                       |
| forms_switchable       | Whether or not this Pokémon has multiple forms and can switch between them.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | *boolean*                                                                                                                       |
| growth_rate            | The rate at which this Pokémon species gains levels.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[GrowthRate](https://pokeapi.co/docs/v2#growthrate)* )         |
| pokedex_numbers        | A list of Pokedexes and the indexes reserved within them for this Pokémon species.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | list*[PokemonSpeciesDexEntry](https://pokeapi.co/docs/v2#pokemonspeciesdexentry)*                                                  |
| egg_groups             | A list of egg groups this Pokémon species is a member of.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[EggGroup](https://pokeapi.co/docs/v2#egggroup)* )*     |
| color                  | The color of this Pokémon for Pokédex search.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonColor](https://pokeapi.co/docs/v2#pokemoncolor)* )     |
| shape                  | The shape of this Pokémon for Pokédex search.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonShape](https://pokeapi.co/docs/v2#pokemonshape)* )     |
| evolves_from_species   | The Pokémon species that evolves into this Pokemon_species.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonSpecies](https://pokeapi.co/docs/v2#pokemonspecies)* ) |
| evolution_chain        | The evolution chain this Pokémon species is a member of.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | *[APIResource](https://pokeapi.co/docs/v2#apiresource)* ( *[EvolutionChain](https://pokeapi.co/docs/v2#evolutionchain)* )           |
| habitat                | The habitat this Pokémon species can be encountered in.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PokemonHabitat](https://pokeapi.co/docs/v2#pokemonhabitat)* ) |
| generation             | The generation this Pokémon species was introduced in.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Generation](https://pokeapi.co/docs/v2#generation)* )         |
| names                  | The name of this resource listed in different languages.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                      |
| pal_park_encounters    | A list of encounters that can be had with this Pokémon species in pal park.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | list*[PalParkEncounterArea](https://pokeapi.co/docs/v2#palparkencounterarea)*                                                      |
| flavor_text_entries    | A list of flavor text entries for this Pokémon species.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | list*[FlavorText](https://pokeapi.co/docs/v2#flavortext)*                                                                          |
| form_descriptions      | Descriptions of different forms Pokémon take on within the Pokémon species.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | list*[Description](https://pokeapi.co/docs/v2#description)*                                                                        |
| genera                 | The genus of this Pokémon species listed in multiple languages.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | list*[Genus](https://pokeapi.co/docs/v2#genus)*                                                                                    |
| varieties              | A list of the Pokémon that exist within this Pokémon species.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | list*[PokemonSpeciesVariety](https://pokeapi.co/docs/v2#pokemonspeciesvariety)*                                                    |

#### Genus **(type)**

| Name     | Description                                             | Type                                                                                                                  |
| -------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| genus    | The localized genus for the referenced Pokémon species | *string*                                                                                                            |
| language | The language this genus is in.                          | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Language](https://pokeapi.co/docs/v2#language)* ) |

#### PokemonSpeciesDexEntry **(type)**

| Name         | Description                                                   | Type                                                                                                                |
| ------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| entry_number | The index number within the Pokédex.                         | *integer*                                                                                                         |
| pokedex      | The Pokédex the referenced Pokémon species can be found in. | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Pokedex](https://pokeapi.co/docs/v2#pokedex)* ) |

#### PalParkEncounterArea **(type)**

| Name       | Description                                                                                      | Type                                                                                                                        |
| ---------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| base_score | The base score given to the player when the referenced Pokémon is caught during a pal park run. | *integer*                                                                                                                 |
| rate       | The base rate for encountering the referenced Pokémon in this pal park area.                    | *integer*                                                                                                                 |
| area       | The pal park area where this encounter happens.                                                  | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[PalParkArea](https://pokeapi.co/docs/v2#palparkarea)* ) |

#### PokemonSpeciesVariety **(type)**

| Name       | Description                                  | Type                                                                                                                |
| ---------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| is_default | Whether this variety is the default variety. | *boolean*                                                                                                         |
| pokemon    | The Pokémon variety.                        | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Pokemon](https://pokeapi.co/docs/v2#pokemon)* ) |

### Stats **(endpoint)**

Stats determine certain aspects of battles. Each Pokémon has a value for each stat which grows as they gain levels and can be altered momentarily by effects in battles.

**GET** https://pokeapi.co/api/v2/stat/{id or name}/

* * id:2
  * name:"attack"
  * game_index:2
  * is_battle_only:false
  * * * * change:2
        * * name:"swords-dance"
          * url:"https://pokeapi.co/api/v2/move/14/"
    * * * change:-1
        * * name:"growl"
          * url:"https://pokeapi.co/api/v2/move/45/"
  * * * * name:"lonely"
        * url:"https://pokeapi.co/api/v2/nature/6/"
    * * * name:"bold"
        * url:"https://pokeapi.co/api/v2/nature/2/"
  * * * url:"https://pokeapi.co/api/v2/characteristic/2/"
  * * name:"physical"
    * url:"https://pokeapi.co/api/v2/move-damage-class/2/"
  * * * name:"ã“ã†ã’ã"
      * * name:"ja"
        * url:"https://pokeapi.co/api/v2/language/1/"

[X] View raw JSON (1.116 kB, 58 lines)

#### Stat **(type)**

| Name              | Description                                                                                   | Type                                                                                                                                |
| ----------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| id                | The identifier for this resource.                                                             | *integer*                                                                                                                         |
| name              | The name for this resource.                                                                   | *string*                                                                                                                          |
| game_index        | ID the games use for this stat.                                                               | *integer*                                                                                                                         |
| is_battle_only    | Whether this stat only exists within a battle.                                                | *boolean*                                                                                                                         |
| affecting_moves   | A detail of moves which affect this stat positively or negatively.                            | [MoveStatAffectSets](https://pokeapi.co/docs/v2#movestataffectsets)                                                                    |
| affecting_natures | A detail of natures which affect this stat positively or negatively.                          | [NatureStatAffectSets](https://pokeapi.co/docs/v2#naturestataffectsets)                                                                |
| characteristics   | A list of characteristics that are set on a Pokémon when its highest base stat is this stat. | list**[APIResource](https://pokeapi.co/docs/v2#apiresource)* ( *[Characteristic](https://pokeapi.co/docs/v2#characteristic)* )*     |
| move_damage_class | The class of damage this stat is directly related to.                                         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[MoveDamageClass](https://pokeapi.co/docs/v2#movedamageclass)* ) |
| names             | The name of this resource listed in different languages.                                      | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                        |

#### MoveStatAffectSets **(type)**

| Name     | Description                                              | Type                                                             |
| -------- | -------------------------------------------------------- | ---------------------------------------------------------------- |
| increase | A list of moves and how they change the referenced stat. | list*[MoveStatAffect](https://pokeapi.co/docs/v2#movestataffect)* |
| decrease | A list of moves and how they change the referenced stat. | list*[MoveStatAffect](https://pokeapi.co/docs/v2#movestataffect)* |

#### MoveStatAffect **(type)**

| Name   | Description                                          | Type                                                                                                          |
| ------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| change | The maximum amount of change to the referenced stat. | *integer*                                                                                                   |
| move   | The move causing the change.                         | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Move](https://pokeapi.co/docs/v2#move)* ) |

#### NatureStatAffectSets **(type)**

| Name     | Description                                                | Type                                                                                                                      |
| -------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| increase | A list of natures and how they change the referenced stat. | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Nature](https://pokeapi.co/docs/v2#nature)* )* |
| decrease | A list of nature sand how they change the referenced stat. | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Nature](https://pokeapi.co/docs/v2#nature)* )* |

### Types **(endpoint)**

Types are properties for Pokémon and their moves. Each type has three properties: which types of Pokémon it is super effective against, which types of Pokémon it is not very effective against, and which types of Pokémon it is completely ineffective against.

**GET** https://pokeapi.co/api/v2/type/{id or name}/

* * id:5
  * name:"ground"
  * * * * name:"generation-v"
        * url:"https://pokeapi.co/api/v2/generation/5/"
  * * * game_index:4
      * * name:"generation-i"
        * url:"https://pokeapi.co/api/v2/generation/1/"
  * * name:"generation-i"
    * url:"https://pokeapi.co/api/v2/generation/1/"
  * * name:"physical"
    * url:"https://pokeapi.co/api/v2/move-damage-class/2/"
  * * * name:"ã˜ã‚ã‚“"
      * * name:"ja"
        * url:"https://pokeapi.co/api/v2/language/1/"
  * * * slot:1
      * * name:"sandshrew"
        * url:"https://pokeapi.co/api/v2/pokemon/27/"
  * * * name:"sand-attack"
      * url:"https://pokeapi.co/api/v2/move/28/"

[X] View raw JSON (2.743 kB, 129 lines)

#### Type **(type)**

| Name                  | Description                                                                                           | Type                                                                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| id                    | The identifier for this resource.                                                                     | *integer*                                                                                                                         |
| name                  | The name for this resource.                                                                           | *string*                                                                                                                          |
| damage_relations      | A detail of how effective this type is toward others and vice versa.                                  | [TypeRelations](https://pokeapi.co/docs/v2#typerelations)                                                                              |
| past_damage_relations | A list of details of how effective this type was toward others and vice versa in previous generations | list**[TypeRelationsPast](https://pokeapi.co/docs/v2#typerelationspast)* ( *[Type](https://pokeapi.co/docs/v2#type)* )*             |
| game_indices          | A list of game indices relevent to this item by generation.                                           | list*[GenerationGameIndex](https://pokeapi.co/docs/v2#generationgameindex)*                                                          |
| generation            | The generation this type was introduced in.                                                           | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Generation](https://pokeapi.co/docs/v2#generation)* )           |
| move_damage_class     | The class of damage inflicted by this type.                                                           | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[MoveDamageClass](https://pokeapi.co/docs/v2#movedamageclass)* ) |
| names                 | The name of this resource listed in different languages.                                              | list*[Name](https://pokeapi.co/docs/v2#name)*                                                                                        |
| pokemon               | A list of details of Pokémon that have this type.                                                    | list*[TypePokemon](https://pokeapi.co/docs/v2#typepokemon)*                                                                          |
| moves                 | A list of moves that have this type.                                                                  | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Move](https://pokeapi.co/docs/v2#move)* )*               |

#### TypePokemon **(type)**

| Name    | Description                                   | Type                                                                                                                |
| ------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| slot    | The order the Pokémon's types are listed in. | *integer*                                                                                                         |
| pokemon | The Pokémon that has the referenced type.    | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Pokemon](https://pokeapi.co/docs/v2#pokemon)* ) |

#### TypeRelations **(type)**

| Name               | Description                                                    | Type                                                                                                                  |
| ------------------ | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| no_damage_to       | A list of types this type has no effect on.                    | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* )* |
| half_damage_to     | A list of types this type is not very effect against.          | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* )* |
| double_damage_to   | A list of types this type is very effect against.              | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* )* |
| no_damage_from     | A list of types that have no effect on this type.              | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* )* |
| half_damage_from   | A list of types that are not very effective against this type. | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* )* |
| double_damage_from | A list of types that are very effective against this type.     | list**[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Type](https://pokeapi.co/docs/v2#type)* )* |

#### TypeRelationsPast **(type)**

| Name             | Description                                                                            | Type                                                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| generation       | The last generation in which the referenced type had the listed damage relations       | *[NamedAPIResource](https://pokeapi.co/docs/v2#namedapiresource)* ( *[Generation](https://pokeapi.co/docs/v2#generation)* ) |
| damage_relations | The damage relations the referenced type had up to and including the listed generation | [TypeRelations](https://pokeapi.co/docs/v2#typerelations)                                                                    |

## Utility **(group)**

### Languages **(endpoint)**

Languages for translations of API resource information.

**GET** https://pokeapi.co/api/v2/language/{id or name}/

* * id:1
  * name:"ja"
  * official:true
  * iso639:"ja"
  * iso3166:"jp"
  * * * name:"Japanese"
      * * name:"en"
        * url:"https://pokeapi.co/api/v2/language/9/"

[X] View raw JSON (0.247 kB, 16 lines)

#### Language **(type)**

| Name     | Description                                                                                   | Type                                         |
| -------- | --------------------------------------------------------------------------------------------- | -------------------------------------------- |
| id       | The identifier for this resource.                                                             | *integer*                                  |
| name     | The name for this resource.                                                                   | *string*                                   |
| official | Whether or not the games are published in this language.                                      | *boolean*                                  |
| iso639   | The two-letter code of the country where this language is spoken. Note that it is not unique. | *string*                                   |
| iso3166  | The two-letter code of the language. Note that it is not unique.                              | *string*                                   |
| names    | The name of this resource listed in different languages.                                      | list*[Name](https://pokeapi.co/docs/v2#name)* |
