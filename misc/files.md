# Files

## Vanilla Files and Objects

### Explicit

* `common/decisions/90_minor_decisions.txt`
  * `stress_loss_rakish_decision`
* `common/scripted_character_templates/00_peasants_template.txt`
  * `beautiful_peasant_character`
* `common/scripted_character_templates/07_ep3_character_templates.txt`
  * `ep3_prostitute_character`
* `common/scripted_effects/00_death_management_effects.txt`
  * `silent_disappearance_effect`
* `common/scripted_effects/00_personal_details_effects.txt`
  * `get_quirk_character_effect`
* `common/scripted_effects/00_romance_effects.txt`
  * `had_sex_with_effect`
* `common/scripted_effects/00_scripted_effects.txt`
  * `disease_data_save_contraction_effect`
* `common/scripted_effects/00_stress_effects.txt`
  * `rakish_brothel_night_effect`
* `common/scripted_effects/20_health_effects.txt`
  * `risk_of_std_from_effect`
* `common/scripted_triggers/00_task_contract_triggers.txt`
  * `can_create_diplomacy_contract_trigger`

### Implicit

* `common/scripted_effects/00_stress_effects.txt`
  * `rakish_brothel_night_effect`
    * => `common/scripted_effects/cpr_stress_effects.txt`
      * `cpr_rakish_brothel_night_effect`
      * `cpr_rakish_brothel_night_prostitute_effect`
* `events/stress_events/stress_trait_coping_decisions_events.txt`
  * `stress_trait_coping_decisions.2001`
  * `stress_trait_coping_decisions.2002`
  * `stress_trait_coping_decisions.2004`

## Carnalitas Files and Objects

### Explicit

* `common/character_interactions/carn_force_start_prostitution_interaction.txt`
  * `carn_force_start_prostitution_interaction`
* `common/character_interactions/carn_force_stop_prostitution_interaction.txt`
  * `carn_force_stop_prostitution_interaction`
* `common/decisions/carn_prostitution_decisions.txt`
  * `carn_work_as_prostitute_decision`
  * `carn_stop_work_as_prostitute_decision`
* `common/on_action/carn_prostitution_on_actions.txt`
  * Entire file
* `common/script_values/carn_prostitution_values.txt`
  * `carn_prostitute_sex_interaction_price_value`
* `common/scripted_effects/zzz_carn_00_romance_effects_overwrite.txt`
  * `had_sex_with_effect`
* `common/scripted_modifiers/carn_prostitution_bad_event_modifier.txt`
  * `carn_prostitution_bad_event_modifier`
* `common/scripted_modifiers/carn_prostitution_good_event_modifier.txt`
  * `carn_prostitution_good_event_modifier`
* `common/scripted_modifiers/carn_prostitution_rank_up_chance_modifier.txt`
  * `carn_prostitution_rank_up_chance_modifier`
* `common/scripted_triggers/carn_prostitution_triggers.txt`
  * `carn_can_be_prostitute_trigger`
* `common/trigger_localization/carn_trigger_localization.txt`
  * `carn_cannot_have_max_number_of_slave_prostitutes`
  * `carn_effective_age_under_value_cutoff`
* `events/carn_prostitution_random_events.txt`
  * Entire file
* `events/carn_slave_prostitution_events.txt`
  * Entire file
