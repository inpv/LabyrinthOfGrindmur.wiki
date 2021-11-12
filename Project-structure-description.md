Welcome to the LabyrinthOfGrindmur wiki!

Description of the project's structure:

<table border=0 cellpadding=0 cellspacing=0 width=781 style='border-collapse:
 collapse;table-layout:fixed;width:587pt'>
 <col width=226 style='mso-width-source:userset;mso-width-alt:8265;width:170pt'>
 <col class=xl6715054 width=133 style='mso-width-source:userset;mso-width-alt:
 4864;width:100pt'>
 <col class=xl6715054 width=158 style='mso-width-source:userset;mso-width-alt:
 5778;width:119pt'>
 <col class=xl6715054 width=264 style='mso-width-source:userset;mso-width-alt:
 9654;width:198pt'>
 <tr height=40 style='height:30.0pt'>
  <td height=40 class=xl6515054 width=226 style='height:30.0pt;width:170pt'>File
  name</td>
  <td class=xl6815054 width=133 style='border-left:none;width:100pt'>Inner
  classes</td>
  <td class=xl6815054 width=158 style='border-left:none;width:119pt'>Imported
  classes and files</td>
  <td class=xl6815054 width=264 style='border-left:none;width:198pt'>Description</td>
 </tr>
 <tr height=60 style='height:45.0pt'>
  <td height=60 class=xl6615054 style='height:45.0pt;border-top:none'>main.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>none</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>Engine, Entity, EventHandler, RectangularRoom</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>Main entry point</td>
 </tr>
 <tr height=40 style='height:30.0pt'>
  <td height=40 class=xl6615054 style='height:30.0pt;border-top:none'>engine.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>Engine</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>Entity, GameMap, EventHandler</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>Renders the entities and the game map</td>
 </tr>
 <tr height=40 style='height:30.0pt'>
  <td height=40 class=xl6615054 style='height:30.0pt;border-top:none'>entity.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>Entity</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>none</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>The class which contains the entities and their data</td>
 </tr>
 <tr height=40 style='height:30.0pt'>
  <td height=40 class=xl6615054 style='height:30.0pt;border-top:none'>input_handlers.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>EventHandler</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>Action, EscapeAction, MovementAction</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>The class that handles events</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl6615054 style='height:15.0pt;border-top:none'>procgen.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>RectangularRoom</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>GameMap, MazeGen</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>Generates game map</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl6615054 style='height:15.0pt;border-top:none'>game_map.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>GameMap</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>tile_types</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>Generates each room in the game map</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl6615054 style='height:15.0pt;border-top:none'>mazegen.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>MazeGen</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>tile_types</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>Generates the maze in each room</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl6615054 style='height:15.0pt;border-top:none'>tile_types.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>none</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>none</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>Contains tile data</td>
 </tr>
 <tr height=80 style='height:60.0pt'>
  <td height=80 class=xl6615054 style='height:60.0pt;border-top:none'>actions.py</td>
  <td class=xl6915054 width=133 style='border-top:none;border-left:none;
  width:100pt'>Action, EscapeAction, MovementAction, ResizeAction</td>
  <td class=xl6915054 width=158 style='border-top:none;border-left:none;
  width:119pt'>none</td>
  <td class=xl6915054 width=264 style='border-top:none;border-left:none;
  width:198pt'>Describes various action types</td>
 </tr>
</table>
