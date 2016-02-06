Welcome to the management-system wiki!

**mgmtsystem_action**  -  Go to Reporting > Management Systems

ValueError: Invalid field 'fold' in leaf "<osv.ExtendedLeaf: ('fold',…

… '=', False) on mgmtsystem_action_stage (ctx: )>



remove line 11 in mgmtsystem_action/board_mgmtsystem_action.xml to solve


<!-- <field name="domain">[('stage_id.fold', '=', False)]</field> -->
