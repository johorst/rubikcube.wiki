
/* 
rot unten -> orange oben
grün vorn -> rechts weiss, blau hinten, links gelb

jede Farbe hat 8 (+1) Steine, davon:
4 Ecksteine mit 3 Farben
4 Kantensteine mit 2 Farben
(plus Basisstein mit 1 Farbe)

3 Operationen: Kipp_links, Kipp_vorn, Dreh

rot:
r_gr_w, r_gr_g, r_bl_w, r_bl_g
r_gr, r_w, r_bl, r_g

 Stellen:
r_1, r_2, r_3, r_4, r_6, r_7, r_8, r_9
r_gr_g, r_gr, r_gr_w, r_g, r_w, r_bl_g, r_bl, r_bl_w
Orientierung: UNTEN

orange:
o_gr_w, o_gr_g, o_bl_w, o_bl_g
o_gr, o_w, o_bl, o_g

 Stellen:
o_1, o_2, o_3, o_4, o_6, o_7, o_8, o_9
o_gr_w, o_gr, o_gr_g, o_g, o_w, o_bl_g, o_bl, o_bl_w
Orientierung: OBEN

grün:
gr_g, gr_w
gr_4, gr_6
Orientierung: VORN

blau:
bl_g, bl_w
bl_4, bl_6
Orientierung: HINTEN

macht die Lösung: */
o_gr_w_OBEN, o_gr_OBEN, o_gr_g_OBEN, o_g_OBEN, o_OBEN, o_w_OBEN, o_bl_g_OBEN, o_bl_OBEN, o_bl_w_OBEN,
gr_g_VORN, gr_VORN, gr_w_VORN, g_LINKS, w_RECHTS, bl_g_HINTEN, bl_HINTEN, bl_w_HINTEN,
r_gr_g_UNTEN, r_gr_UNTEN, r_gr_w_UNTEN, r_g_UNTEN, r_UNTEN, r_w_UNTEN, r_bl_g_UNTEN, r_bl_UNTEN, r_bl_w_UNTEN

//bewegt die obere Ebene um 90° nach rechts
Dreh(){
1_, 2_, 3_, 4_, 5_, 6_, 7_, 8_, 9_,
,,,,,,,,
,,,,,,, -> 
7_, 4_, 1_, 8_, 5_, 2_, 9_, 6_, 3_,
,,,,,,,,
,,,,,,,}

Kipp_links(){
O_1, O_2, O_3, O_4, O_5, O_6, O_7, O_8, O_9,
V_4, V_5, V_6, L_5, 	 R_5, H_4, H_5, H_6,
U_1, U_2, U_3, U_4, U_5, U_6, U_7, U_8, U_9
->
O_3, V_6, U_3, O_6, R_5, U_6, O_9, H_6, U_9,
O_2, V_5, U_2, O_5, 	 U_5, O_8, H_5, U_8,
O_1, V_4, U_1, O_4, L_5, U_4, O_7, H_4, U_7
}

Kipp_vorn(){
O_1, O_2, O_3, O_4, O_5, O_6, O_7, O_8, O_9,
V_4, V_5, V_6, L_5, 	 R_5, H_4, H_5, H_6,
U_1, U_2, U_3, U_4, U_5, U_6, U_7, U_8, U_9
->
O_7, O_8, O_9, H_4, H_5, H_6, U_7, U_8, U_9,
O_4, O_5, O_6, L_5, 	 R_5, U_4, U_5, U_6,
O_1, O_2, O_3, V_4, V_5, V_6, U_1, U_2, U_3,
}
