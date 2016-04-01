CREATE TABLE zakaznik
(
	zakaznik_id serial,
	meno character varying(15) NOT NULL,
	priezvisko character varying(15) NOT NULL,
	

	PRIMARY KEY (zakaznik_id)
);

CREATE TABLE auto
(
	auto_id serial
	nazov character varying(15) NOT NULL,
	model character varying(15) NOT NULL,
	rok_vyroby date NOT NULL,
	zaruka boolean NOT NULL,
	najazdene_km integer NOT NULL,
	PRIMARY KEY (auto_id)
);

CREATE TABLE objednavka
(
	objednavka_id serial,
	PRIMARY KEY (objednavka_id),
	FOREING KEY (zakaznik_id)
);

CREATE TABLE zamestnanec
(
	zamestnanec_id serial,
	meno character varying(15) NOT NULL,
	priezvisko character varying(15) NOT NULL,
	plat float NOT NULL,
	datum_narodenia date,
	zamestnany_od date,

	PRIMARY KEY (zamestnanec_id)
);

CREATE TABLE typ_opravy
(
	typ_opravy_id serial,
	nazov character varying(20) NOT NULL,
	cena float,

	PRIMARY KEY (typ_opravy_id)
);

